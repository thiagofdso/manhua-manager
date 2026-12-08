# Análise de migração do backend para Go

## Recomendação

O backend pode ser implementado integralmente em Go, mantendo as integrações JavaScript como processos ou workers especializados. A recomendação inicial é uma migração gradual, começando pelo proxy de imagens e avançando para coordenação de consultas e tarefas conforme as medições justifiquem.

A avaliação se baseia na leitura do código. Ainda não há benchmarks que comprovem ganho de latência, capacidade ou memória. Rede, inicialização de navegadores e acesso a arquivos são hipóteses de gargalos; uma reescrita não elimina esses custos automaticamente.

Antes da migração, coletar a linha de base conforme [observabilidade.md](observabilidade.md). Este arquivo documenta uma proposta: nenhuma implementação Go, alteração de infraestrutura ou migração de dados foi executada como parte da análise.

## Funcionalidades atuais e viabilidade

| Funcionalidade | Implementação atual | Viabilidade em Go | Prioridade sugerida |
| --- | --- | --- | --- |
| Biblioteca e progresso | Rotas Flask, leitura e escrita de `database.json` | Alta; preservar regras de capítulo e navegação | Posterior ao piloto |
| Favoritos e ordenação | Regras em `server.py` | Alta; ganho de velocidade possivelmente pequeno em uso pessoal | Posterior ao piloto |
| Último capítulo, dia de atualização e hiato | Campos e regras da biblioteca | Alta; preservar validação e semântica dos campos | Junto da biblioteca |
| Notificações | API e `notifications.json` | Alta; requer gravação consistente com as atualizações | Junto da persistência |
| Catálogos por domínio | Nove importadores externos, com cache JSON | Alta para HTTP/parsing; integrações de navegador exigem adaptação | Por domínio |
| Catálogo agregado `all` | `importers/all_cache.py`, leitura dos caches locais | Alta; indexação ou cache em memória podem evitar trabalho repetido | Após medir volume e custo |
| Importação para a biblioteca | Deduplicação por título/URL e definição de campos | Alta; preservar comportamento de duplicatas e ordenação | Junto da biblioteca |
| Extração HTML e navegação | Funções específicas em `server.py` | Alta, com adaptação dos parsers | Por domínio |
| MangaFire | API HTTP e geração dinâmica de token em Node | Alta para coordenação; manter JavaScript inicialmente | Etapa posterior |
| Comix e ManhuaUS | Subprocessos Node/Puppeteer/Brave | Go pode coordenar os mesmos extratores | Após resolver ciclo de vida do navegador |
| Catálogos dinâmicos | Scripts Node, incluindo ManhuaTop | Mesmo modelo de worker especializado | Junto dos respectivos importadores |
| Capítulos em lote | Até 50 capítulos e executor de cinco threads por chamada | Alta; usar concorrência limitada e cancelamento | Segunda candidata |
| Proxy de imagens | HTTP síncrono, imagem completa em memória | Alta; adequado a streaming e conexões reutilizadas | Primeira candidata |
| Verificação de atualizações | Laço sequencial por obra | Alta; tarefas com concorrência controlada | Após estruturar persistência |
| Agendamento diário | Thread no processo Flask | Alta; garantir um único agendador ativo | Junto da rotina |
| Arquivos do frontend/PWA | Flask serve arquivos locais | Alta; preservar URLs, MIME e comportamento de cache | Consolidação final |

O suporte a leitura de capítulos e o suporte a importação de catálogo são capacidades distintas. O registro atual também lista domínios sem importador habilitado; a migração deve preservar essa distinção.

## Evidências e oportunidades

### Proxy de imagens

`proxy_image`, em `server.py`, chama `resp.read()` e só então cria a resposta. Cada transferência retém a imagem inteira em memória antes de iniciar sua entrega pelo handler.

Em Go, propor um cliente HTTP reutilizado e cópia progressiva do corpo para a resposta, com fechamento do upstream, prazos e propagação de cancelamento. Preservar as regras de `Referer`, `User-Agent`, cookies de sessão e `Content-Type` por origem.

O benefício esperado é menor buffering e início mais cedo da entrega. Streaming também pode ser implementado em Python: comparar separadamente a mudança de arquitetura e a de linguagem. Depois de iniciar uma resposta em streaming, falhas da origem já não podem ser transformadas livremente em uma resposta JSON com outro status; definir e testar esse comportamento.

### Inicialização de navegadores e processos

`comix_provider.py` e `manhuaus_provider.py` executam scripts que abrem e fecham o Brave por extração. Os scripts utilizam um diretório de perfil compartilhado. Isso limita a estratégia de paralelismo e pode causar conflitos se várias instâncias tentarem usar o mesmo perfil.

Propor um worker Node persistente, com fila limitada, sessões administradas e isolamento de perfis/contextos conforme a necessidade de cada site. Reutilizar um navegador exige lidar com falhas, páginas abandonadas, expiração de cookies e reinicialização do worker.

O primeiro piloto Go pode continuar chamando os scripts atuais para preservar equivalência. Medir a transformação em worker persistente como uma mudança própria. A troca do processo coordenador não acelera diretamente navegação, execução de JavaScript ou desafios dos sites.

### MangaFire

`mangafire_provider.py` obtém assets do site e executa JavaScript com Node para gerar tokens. Manter esse mecanismo inicialmente evita reimplementar código externo sujeito a mudanças.

Um worker JavaScript persistente pode reduzir inicializações repetidas. Definir invalidação e renovação dos assets, tratamento de erros, correlação e limites de execução. O tempo de geração do token deve ser medido separadamente do HTTP externo.

### Concorrência e lotes

O endpoint de lotes cria um `ThreadPoolExecutor(max_workers=5)` por chamada. O importador MGeko também utiliza um executor próprio. A quantidade total de tarefas cresce com as chamadas simultâneas.

Em Go, usar filas ou semáforos com limites globais, por domínio e por recurso. Navegadores devem ter limite independente das consultas HTTP simples. Propagar `context.Context` às requisições e tarefas; definir quais tarefas podem continuar após a desconexão do cliente.

Preservar ordenação dos capítulos, limite de 50, validação de intervalo e erros por capítulo. Aumentar concorrência pode elevar bloqueios e falhas dos sites, portanto o número de goroutines não é uma meta de desempenho.

### Persistência

As funções de armazenamento leem e regravam arquivos JSON completos. As sequências de leitura, alteração e escrita não possuem transação entre si. A rotina de atualização mantém uma cópia da biblioteca durante consultas externas e pode salvar posteriormente um estado antigo sobre alterações recentes.

Recomenda-se SQLite com transações e atualizações por registro. Obter dados para consulta externa sem manter uma transação longa; ao persistir o resultado, verificar se o estado relevante ainda permite a atualização. Garantir consistência entre alteração de capítulo e criação de notificação.

A migração de persistência pode ocorrer ainda em Python e deve ter sua própria medição. O banco de telemetria proposto em `observabilidade.md` é independente do banco funcional da aplicação.

### Catálogo agregado

`AllCacheImporter` percorre arquivos `import_cache_*.json`, agrega páginas/consultas, deduplica por `urlTemplate`, filtra títulos, ordena e pagina em blocos de 40 itens. Essa funcionalidade depende de dados locais e pode ser medida sem a variação dos sites externos.

Se o volume justificar, avaliar índice persistente ou snapshot em memória invalidado quando os caches mudarem. Manter identificação do domínio, paginação e critérios de duplicação. Otimizar o algoritmo pode ter mais efeito do que apenas traduzir o mesmo percurso para Go.

### Agendamento e execução HTTP

O agendador inicia dentro do processo Python e seu estado de controle é local ao processo. Na convivência entre serviços ou ao aumentar workers, garantir um único responsável pelo agendamento e impedir execuções concorrentes indesejadas.

O serviço atual executa `server.py`, que usa `app.run`. Registrar essa configuração na linha de base e avaliar separadamente uma configuração de produção do servidor Python, para não atribuir à linguagem ganhos decorrentes apenas da troca do servidor HTTP.

## Por que Go neste cenário

O trabalho predominante é coordenação de HTTP, transferência de imagens, acesso a dados e execução de tarefas externas. Go oferece mecanismos apropriados para concorrência e uma biblioteca HTTP com clientes e transports reutilizáveis. Essa adequação torna Go uma opção razoável para o projeto; o ganho concreto deve vir dos benchmarks.

Rust também é viável. A análise atual não identificou um algoritmo intensivo em CPU que exija priorizá-lo. Uma decisão diferente pode fazer sentido se profiling mostrar processamento de imagens, compressão ou outra etapa pesada, ou se o orçamento de memória exigir controle adicional.

Um executável Go simplifica a entrega da parte reescrita, mas o sistema completo continuará dependendo de Node, navegador e eventualmente Xvfb enquanto esses fluxos forem mantidos. A escolha do driver SQLite também influencia a compilação e as dependências de distribuição.

## Organização proposta em Go

Começar com poucos pacotes e separação de responsabilidades, sem exigir um serviço separado para cada domínio:

| Área | Responsabilidade |
| --- | --- |
| Entrada HTTP | Rotas compatíveis, validação, respostas e correlação |
| Serviço de biblioteca | Progresso, favoritos, ordenação e importação |
| Repositório | Transações e persistência da biblioteca/notificações |
| Provedores | Contrato comum de capítulos, navegação e catálogo; capacidades opcionais |
| Proxy | Transferência de imagens e políticas por origem |
| Executor de tarefas | Lotes, limites, prazos e rotina de atualização |
| Integração Node | Protocolo do worker e administração de seu ciclo de vida |
| Telemetria | Mesmo contrato de operações e identificação de implementação/versão |

Usar inicialmente `net/http`, `context`, `encoding/json`, `database/sql` com driver SQLite escolhido, `log/slog` e `testing`. Selecionar um parser HTML quando os padrões exigirem estrutura de DOM. Framework HTTP, ORM e broker de mensagens não são pré-requisitos.

Reutilizar `http.Client` e `Transport`, configurar prazos e limites de conexões e fechar corpos de resposta. Configurar o pool SQL de acordo com o driver e o comportamento do SQLite; mais conexões não garantem mais capacidade de escrita.

## Compatibilidade e riscos de portabilidade

- Preservar caminhos, métodos, códigos de status e formatos JSON utilizados pelo frontend web e pelo Flutter.
- Conferir campos ausentes versus `null`, listas vazias versus `null`, tipos numéricos e unidades de timestamps. Em Go, representar campos opcionais explicitamente.
- Preservar o relacionamento entre número de capítulo, ID externo, `next` e `prev`. Nem toda navegação se resume a incrementar um inteiro.
- Cobrir favoritos, mudança de grupo, reordenação, normalização de URLs, deduplicação de importação e origem dos itens do catálogo `all`.
- Validar os parsers com fixtures. O `regexp` padrão de Go não aceita lookahead/lookbehind; existem padrões Python com lookahead nos importadores. A tradução literal pode falhar ou alterar o resultado. Preferir parsing estrutural quando apropriado.
- Garantir que timeout do subprocesso também finalize seus descendentes quando necessário. Encerrar apenas Node pode deixar navegador ou Xvfb em execução.
- Evitar escrita simultânea de Python e Go nos mesmos arquivos JSON. Um mutex em um processo não coordena o outro.
- Preservar CORS, URLs da PWA e acesso ao proxy durante a troca de serviços.
- No worker Node, separar mensagens de resultado e diagnóstico; incluir versão do protocolo, identificador da tarefa e erros estruturados.

## Plano de migração gradual

### Etapa 0 — Linha de base e contratos

Implementar a telemetria e os benchmarks de [observabilidade.md](observabilidade.md). Registrar ambiente e configuração HTTP atuais. Usar os testes em `tests/` como referência das regras existentes e transformar exemplos representativos em fixtures independentes de implementação.

Critério de saída: resultados reproduzíveis por operação, domínio e estado de cache, com verificação funcional e dados arquivados.

### Etapa 1 — Piloto do proxy

Criar o endpoint equivalente em Go e executar em porta separada. Usar fixtures locais para comparar bytes, headers relevantes, latência até primeiro byte, transferência completa, memória e falhas.

Para disponibilizar o piloto pela URL já usada pelos clientes, encaminhar a rota do proxy a Go por uma camada de roteamento explícita. Essa camada pode ser um gateway/reverse proxy ou, temporariamente, um encaminhamento pelo servidor existente. Medir o custo do caminho escolhido.

Manter biblioteca e notificações sob responsabilidade do Python nessa etapa. O acesso aos cookies necessários ao proxy deve ter contrato explícito, sem múltiplos escritores de arquivos de sessão.

Critério de saída: equivalência das imagens e políticas de origem, cancelamento validado e benefício mensurável no cenário prioritário, sem regressão material de confiabilidade.

### Etapa 2 — Provedores e consultas em lote

Migrar primeiro provedores HTTP/HTML de menor complexidade, mantendo as integrações Node existentes. Centralizar limites de concorrência e reproduzir respostas ordenadas e falhas parciais dos lotes.

Enquanto Python for dono da biblioteca, resolver os dados necessários por uma interface interna ou manter a rota de entrada no Python. Evitar que o serviço Go passe a alterar os JSONs compartilhados para conseguir executar o lote.

Avaliar worker persistente de navegador e token em um experimento separado, com telemetria por etapa e política de sessões.

### Etapa 3 — Persistência e regras da biblioteca

Escolher o responsável pela escrita e migrar a persistência com janela controlada de alteração de dados. Gerar backup, importar IDs/campos existentes e validar contagens e conteúdo. Desativar o escritor anterior antes de ativar o novo.

Migrar CRUD, notificações, importação e regras de ordenação como um conjunto consistente, com transações. A mudança para SQLite pode ter sido concluída antes em Python; nesse caso, tratar a transferência da responsabilidade pela escrita como uma etapa própria.

### Etapa 4 — Rotinas e consolidação

Transferir o agendamento para um único responsável, implementar execução idempotente conforme as regras do produto e migrar os componentes restantes quando houver benefício operacional ou de manutenção.

Consolidar configuração, serviço systemd, distribuição de arquivos web, documentação e desligamento dos componentes Python que não forem mais usados. A remoção dos workers JavaScript não é condição para concluir a migração do backend coordenador.

## Validação, adoção e retorno à versão anterior

Comparar a implementação atual, otimizações em Python e o piloto Go com os mesmos cenários. Separar efeitos de linguagem, streaming, persistência, cache, servidor HTTP e concorrência.

Adotar um componente quando entregar resultados equivalentes, benefício repetível no indicador escolhido e um custo de manutenção aceitável. Definir os limites numéricos de aceitação após conhecer a linha de base, antes de selecionar o resultado vencedor.

Executar testes de contrato, fixtures por domínio, testes de erros/timeouts e concorrência. No Go, incluir o detector de corridas nos testes aplicáveis e benchmarks locais dos pontos que profiling identificar. Testes contra sites reais complementam os controlados e não substituem a equivalência determinística.

Manter a configuração de roteamento anterior para retornar o proxy ou as consultas ao Python durante o piloto. Para leitura, uma comparação em paralelo pode ajudar, mas não duplicar consultas externas indiscriminadamente nem executar gravações em ambos os lados.

Depois da migração de dados, rollback precisa de um procedimento próprio: schema compatível ou conversão reversa validada, interrupção dos escritores e preservação das alterações recentes. Restaurar um backup antigo pode perder progresso e notificações; não tratar rollback de dados como simples troca de binário.

## Próxima decisão

A primeira entrega recomendada é a instrumentação do backend atual. Após obter os dados, selecionar o proxy como piloto se buffering, memória ou latência de entrega forem relevantes. Se o maior custo estiver na inicialização do navegador, priorizar o worker persistente antes de ampliar a reescrita.

Não há estimativa de aceleração ou prazo nesta análise: ambos dependem do volume real, dos cenários prioritários, da compatibilidade dos provedores e das medições iniciais.

## Referências

- [Plano de observabilidade e comparação do projeto](observabilidade.md).
- [Go: concorrência](https://go.dev/doc/effective_go#concurrency).
- [Go: clientes e servidor HTTP](https://pkg.go.dev/net/http).
- [Go: contexto e cancelamento](https://pkg.go.dev/context).
- [Go: sintaxe de expressões regulares](https://pkg.go.dev/regexp/syntax).
- [Go: administração de conexões SQL](https://go.dev/doc/database/manage-connections).
- [Go: detector de corridas](https://go.dev/doc/articles/race_detector).
- [Flask: implantação em produção](https://flask.palletsprojects.com/en/stable/deploying/).
