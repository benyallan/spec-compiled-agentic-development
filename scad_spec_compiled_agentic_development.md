# SCAD — Spec-Compiled Agentic Development

**Autor:** Beny Allan  
**Versão:** 1.0 (Novembro de 2026)  
**Licença:** Apache License 2.0 (Veja o arquivo [LICENSE](./LICENSE) para detalhes)

> **Resumo:** Uma metodologia de engenharia de software de ponta a ponta projetada para eliminar alucinações, conflitos de integração e desperdício de tokens no desenvolvimento assistido por Inteligência Artificial em equipe.

---

## O Problema que o SCAD Resolve

Quando dois ou mais desenvolvedores trabalham em paralelo utilizando agentes de IA (como Claude Desktop, Claude Code ou Cursor) sem uma camada rigorosa de governança prévia, ocorre a **divergência de contexto**: cada sessão de IA toma microdecisões diferentes de arquitetura, modelagem de dados, nomenclatura e tratamento de erros. Na hora de integrar o código, as peças não encaixam.

O **SCAD (*Spec-Compiled Agentic Development*)** resolve esse gargalo invertendo o fluxo tradicional: em vez de tentar alinhar o código depois de gerado pela IA, **compilamos e minificamos a realidade do negócio, as restrições físicas e a arquitetura interna antes que a primeira linha de código seja escrita**.

---

## Visão Geral do Fluxo SCAD

```mermaid
flowchart TD
    subgraph F1 ["Fase I: Engenharia de Realidade e Topologia (ERT)"]
        S1_1["1.1 Imersão Investigativa de Domínio"] --> S1_2["1.2 Auditoria de Infraestrutura Física e Borda"]
        S1_2 --> S1_3["2.1 Seleção Poliglota de Ecossistema"]
        S1_3 <-->|"Loop de Calibragem"| S1_4["2.2 Refinamento Topológico e Trade-offs"]
    end

    subgraph F2 ["Fase II: Arquitetura Estrutural e Design Evolutivo (AEDE)"]
        S2_1["1.1 Granularidade e Desacoplamento de Entidades"] --> S2_2["1.2 Estratégia de Multi-Tenancy"]
        S2_2 --> S2_3["2.1 Abstração de Serviços Externos (Interfaces/Adapters)"]
        S2_3 --> S2_4["2.2 Padrões de Engenharia e Manutenabilidade"]
    end

    subgraph F3 ["Fase III: Compilação de Contexto, Governança e Fatiamento (CCGA)"]
        S3_1["1.1 MASTER_SPEC.md -> AI_CONTEXT.min.md"] --> S3_2["1.2 Diretrizes de Economia de Tokens (AST / RTK)"]
        S3_2 --> S3_3["2.1 Geração de Skills (CI, Testes, Arquitetura)"]
        S3_3 --> S3_4["2.2 Protocolo de Contenção de Falhas Preexistentes"]
        S3_4 --> S3_5["3.1 & 3.2 Cards Autossuficientes e Grafo de Dependências"]
    end

    subgraph F4 ["Fase IV: Execução Paralela, Auditoria e QA Híbrido (EAQH)"]
        S4_1["1.1 Execução Paralela Sob Contrato Único"] --> S4_2["1.2 Auditoria Agêntica + Orientação Humana"]
        S4_2 --> S4_3["2.1 QA Agêntico Determinístico"]
        S4_3 --> S4_4["2.2 QA Humano Sensorial (UX/UI)"]
        S4_4 -->|"Falhas viram novos cards"| S3_5
        S4_4 -->|"Produção Contínua (DEV vs PROD)"| F1
    end

    F1 --> F2 --> F3 --> F4
```

---

## Fase I: Engenharia de Realidade e Topologia (ERT)

**Objetivo:** Substituir a coleta passiva de requisitos por uma investigação forense da operação do cliente, seguida pelo desenho calibrado de um ecossistema tecnológico. Enquanto na engenharia tradicional decisões críticas são empurradas para a codificação, a ERT elimina a incerteza antes de qualquer geração de código.

> *Nota de Escala:* A ERT é dividida em duas seções que podem ser conduzidas por um único Arquiteto Principal em equipes enxutas ou divididas entre Analistas de Domínio e Arquitetos de Soluções em organizações maiores.

---

### Seção 1: Mapeamento de Realidade e Restrições (O "Terreno")
*Foco: Compreender profundamente a operação, as leis, os riscos invisíveis e os limites físicos do ambiente do cliente antes de discutir qualquer tecnologia.*

#### 1.1. Imersão Investigativa de Domínio
* **Objetivo:** Transformar o arquiteto em um especialista funcional no negócio do cliente em tempo comprimido, identificando não apenas os desejos declarados, mas as dores ocultas, vulnerabilidades legais e pontos de falha operacional.
* **Como funciona na prática:** Em vez de atuar como um anotador de pedidos, o arquiteto conduz uma investigação ativa sobre como a empresa gera valor, onde perde eficiência e o que pode paralisar sua operação:
  * **Mapeamento de Fluxo e Gargalos:** Acompanhamento da rotina real de ponta a ponta para localizar etapas manuais redundantes, filas invisíveis, retrabalho e pontos de estrangulamento financeiro ou operacional.
  * **Blindagem Jurídica e Regulatória:** Estudo aprofundado da legislação, normas fiscais, trabalhistas, sanitárias ou setoriais que regem a atividade do cliente, fechando brechas de *compliance* que muitas vezes o próprio cliente desconhece.
  * **Engenharia de Contingência e Resiliência:** Antecipação sistemática de falhas do mundo físico e humano (*o que ocorre se a internet cair no horário de pico? Como continuar sem energia elétrica? Quais travas impedem erro humano sob pressão?*).
  * **Proposição Ativa de Funcionalidades:** Somente após dominar o negócio, as leis e os cenários de falha, o arquiteto define o conjunto de funcionalidades — entregando uma solução que resolve tanto o pedido explícito quanto os riscos estruturais ignorados.

#### 1.2. Auditoria de Infraestrutura Física e Borda
* **Objetivo:** Mapear o parque tecnológico, os periféricos e as condições ambientais reais onde a solução vai operar, garantindo que a arquitetura respeite os limites físicos da operação.
* **Como funciona na prática:** Sistemas projetados apenas para ambientes ideais de laboratório falham no balcão, na fábrica ou no campo. Realiza-se um inventário técnico completo:
  * **Capacidade Computacional Existente vs. Orçamento:** Levantamento detalhado dos computadores, servidores locais, smartphones, tablets ou coletores já utilizados pelo cliente (CPU, RAM, sistema operacional, armazenamento) e a viabilidade financeira de aquisição de novos equipamentos.
  * **Periféricos e Hardware de Borda:** Identificação de dispositivos físicos acoplados ao fluxo diário — impressoras térmicas e fiscais, leitores de código de barras/QR Code, balanças, catracas, terminais de pagamento (POS) ou sensores industriais — e seus protocolos de comunicação.
  * **Condições Ambientais e de Conectividade:** Avaliação da estabilidade da rede local (cabeada ou Wi-Fi), largura de banda, zonas de sombra de sinal e fatores físicos (calor, poeira, umidade, mobilidade do operador).

---

### Seção 2: Arquitetura de Ecossistema e Topologia (A "Planta")
*Foco: Projetar a solução como um ecossistema integrado de softwares e calibrar os trade-offs de infraestrutura até atingir o equilíbrio ideal entre simplicidade e robustez.*

#### 2.1. Seleção Poliglota de Ecossistema
* **Objetivo:** Desenhar a arquitetura da solução completa — encarando o software não como um produto isolado, mas como um meio integrado de entrega de valor — e escolher a tecnologia mais adequada para cada peça do sistema.
* **Como funciona na prática:** Abandona-se o viés de forçar uma única linguagem ou framework a resolver tudo. Com base no domínio (1.1) e no hardware (1.2), a solução é dividida em módulos especializados que formam um **ecossistema altamente integrado**:
  * **Especialização por Camada e Dispositivo:** Cada ponto de contato recebe a stack ideal para sua função (ex.: aplicações desktop nativas e leves para comunicação direta com periféricos locais; aplicativos móveis *offline-first* para operação em campo; APIs de alta concorrência para o núcleo de processamento).
  * **Persistência Poliglota:** Seleção criteriosa dos bancos de dados conforme a natureza da informação — bancos relacionais para integridade transacional e fiscal, bancos orientados a documentos ou chave-valor para telemetria, cache ou sincronização de estado.
  * **Definição de Fronteiras:** Mapeamento claro das responsabilidades de cada módulo para evitar sobreposição de regras de negócio entre componentes diferentes.

#### 2.2. Refinamento Topológico e Trade-offs (Loop 2.1 $\leftrightarrow$ 2.2)
* **Objetivo:** Estressar as escolhas tecnológicas contra critérios de escala, latência, custo operacional e manutenção, definindo a topologia de comunicação e hospedagem antes de congelar a especificação.
* **Como funciona na prática:** Atua como um filtro de engenharia pragmática que evita tanto a subengenharia quanto o *overengineering*, operando em **ciclo iterativo (loop) com a Etapa 2.1**:
  * **Topologia de Comunicação e Mensageria:** Definição de como os módulos conversam — chamadas síncronas (RESTful, GraphQL, gRPC), tempo real (WebSockets) ou processamento assíncrono via filas e *brokers* de eventos.
  * **Dimensionamento de Ferramentas (Anti-Overengineering):** Avaliação crítica de custo-benefício técnico (ex.: avaliar se o volume exige um cluster robusto como Apache Kafka ou se uma estrutura enxuta como Redis resolve com menor complexidade operacional).
  * **Estratégia de Hospedagem e Execução:** Definição da infraestrutura de produção — VPS dedicada, instâncias *headless*, containers, nuvem gerenciada ou topologia híbrida (servidor local sincronizando com a nuvem para operação ininterrupta sem internet).
  * **O Loop de Calibragem (2.2 $\leftrightarrow$ 2.1):** Sempre que a definição de topologia, custo de servidor ou protocolo revelar um gargalo ou complexidade desnecessária, o arquiteto retorna à **Etapa 2.1**, ajusta o componente e reavalia o conjunto até que todas as peças se encaixem sem ambiguidade.

---

### Saída da Fase I (Entregável)
A **Engenharia de Realidade e Topologia** é concluída quando não restam decisões externas ou de infraestrutura em aberto para serem improvisadas durante a programação. Esse diagnóstico consolidado alimenta diretamente a **Fase II**, onde a arquitetura interna do software e do banco de dados é blindada.

---

## Fase II: Arquitetura Estrutural e Design Evolutivo (AEDE)

**Objetivo:** Definir as fundações internas do software para garantir escalabilidade, isolamento de dados, manutenabilidade e capacidade de evolução futura sem reescrita do núcleo. Enquanto a Fase I resolve o *mundo externo* e a *topologia de infraestrutura*, a Fase II blinda a *estrutura interna do código e do banco de dados* antes que qualquer agente de IA comece a implementar funcionalidades.

---

### Seção 1: Modelagem de Dados e Estratégia de Isolamento
*Foco: Estruturar a persistência e a fronteira lógica dos dados pensando não apenas na entrega imediata, mas nas regras de negócio futuras e no crescimento da base de clientes.*

#### 1.1. Granularidade e Desacoplamento Estratégico de Entidades
* **O que é:** Separação intencional de entidades no banco de dados mesmo quando uma modelagem simplificada pareceria suficiente no curto prazo.
* **Na prática:** Em vez de agrupar atributos em tabelas monolíticas por conveniência inicial, o arquiteto isola domínios sensíveis a mudanças (ex.: separar dados de endereços, perfis fiscais ou parâmetros de cobrança da tabela principal de clientes). Isso garante suporte nativo a múltiplos vínculos, histórico de alterações e regras fiscais ou logísticas complexas em fases posteriores sem migrações destrutivas.

#### 1.2. Estratégia de Multi-Tenancy e Fronteiras de Dados
* **O que é:** Definição rigorosa do modelo de isolamento lógico ou físico entre os diferentes clientes/inquilinos (*tenants*) que operarão no ecossistema.
* **Na prática:** Estabelece-se de antemão se o isolamento ocorrerá por identificador lógico na mesma base (*Shared Database, Shared Schema* via chave de inquilino/subdomínio), por *schemas* dedicados ou por bancos de dados isolados. Essa decisão torna-se uma regra inviolável para toda a camada de acesso a dados, impedindo vazamentos de contexto e garantindo que consultas e filas já nasçam preparadas para a escala comercial.

---

### Seção 2: Desacoplamento de Domínio e Extensibilidade
*Foco: Blindar o núcleo de negócio contra a volatilidade de serviços externos e estabelecer padrões técnicos que permitam trocar ou expandir peças com atrito próximo de zero.*

#### 2.1. Abstração de Serviços Externos (Interfaces e *Adapters*)
* **O que é:** Criação de contratos internos desacoplados para toda dependência crítica externa ao núcleo do sistema.
* **Na prática:** Componentes como gateways de pagamento, provedores de mensageria, serviços de armazenamento ou APIs fiscais nunca são chamados diretamente dentro das regras de negócio. Mesmo que o projeto inicie operando com apenas um fornecedor, a arquitetura exige interfaces e adaptadores próprios. Isso permite operar múltiplos provedores simultaneamente (roteamento/contingência) ou substituir um fornecedor inteiro no futuro sem alterar o domínio da aplicação.

#### 2.2. Padrões de Engenharia e Manutenabilidade
* **O que é:** Definição explícita das convenções estruturais que guiarão a escrita do código por humanos e agentes de IA.
* **Na prática:** Padronizam-se os mecanismos de transporte de dados e controle de fluxo (como uso de DTOs, *Value Objects*, identificadores ordenáveis como ULID/UUID, *pipelines* de processamento, eventos de domínio e tratamento padronizado de exceções). Ao cravar esses padrões antes da codificação, impede-se que diferentes desenvolvedores ou sessões de IA adotem estilos conflitantes.

---

### Saída da Fase II (Entregável)
Ao concluir a **Arquitetura Estrutural e Design Evolutivo**, o arquiteto possui o **Blueprint Estrutural Completo** — a união entre a realidade operacional (Fase I) e as regras internas de engenharia (Fase II). Esse conjunto serve de insumo direto para a compilação do **Arquivo `.md` Base** e a geração das **Skills de Governança** na Fase III.

---

## Fase III: Compilação de Contexto, Governança Agêntica e Fatiamento Atômico (CCGA)

**Objetivo:** Transformar todo o conhecimento arquitetural e estrutural das Fases I e II em artefatos executáveis por agentes de Inteligência Artificial com máxima economia de tokens, determinismo técnico e isolamento de escopo. É nesta fase que o projeto deixa de ser um plano humano e torna-se uma linha de montagem governada por regras invioláveis e tarefas autossuficientes prontas para um quadro Kanban (Trello, Jira, Linear, GitHub Projects).

---

### Seção 1: Especificação Mestre, Minificação Semântica e Diretrizes de Eficiência
*Foco: Consolidar a Fonte Única da Verdade e otimizar tanto a leitura pelo modelo quanto o consumo de tokens durante todo o ciclo de desenvolvimento.*

#### 1.1. Consolidação e Minificação Semântica (`MASTER_SPEC.md` $\rightarrow$ `AI_CONTEXT.min.md`)
* **O que é:** Separação intencional entre o documento de governança humana e o artefato compilado para consumo dos agentes de IA.
* **Na prática:** Todas as decisões de negócio, hardware, topologia, modelagem de dados e contratos desacoplados são reunidas no `MASTER_SPEC.md` (legível e editável por humanos). Em seguida, solicita-se à IA que "minifique" esse documento — removendo prosa discursiva, conectivos e redundâncias, mas preservando 100% das restrições técnicas, esquemas e regras em sintaxe ultra-densa (`AI_CONTEXT.min.md`). Assim como minificar um CSS, isso reduz drasticamente o custo de tokens por sessão e aumenta a precisão de atenção do LLM ao eliminar ruído linguístico. Sempre que o arquiteto altera uma regra no arquivo fonte, recompila-se a versão minificada.

#### 1.2. Diretrizes de Economia de Tokens e Navegação Estrutural
* **O que é:** Regras explícitas que instruem os agentes de IA sobre *como* ler, buscar e manipular a base de código sem desperdício de janela de contexto.
* **Na prática:** Configura-se a direção operacional da IA exigindo o uso de ferramentas e técnicas de compactação e busca estruturada — como **navegação por grafos de dependência/AST** (para localizar símbolos, chamadas e relações sem carregar arquivos inteiros desnecessariamente) e ferramentas de compressão/filtragem de saída como **RTK (*Retrieval / Token Compression*)** para enxugar logs de terminal, *diffs* e buscas. O agente é proibido de fazer varreduras cegas no repositório.

---

### Seção 2: Geração de *Skills* de Governança e Protocolos de Exceção
*Foco: Criar as "leis operacionais" que toda instância de IA da equipe deve obedecer rigorosamente a cada tarefa executada.*

#### 2.1. Derivação Automática de *Skills* Técnicas e de Fluxo
* **O que é:** Empacotamento das regras do projeto e das boas práticas de engenharia em arquivos de instrução modular (*Skills* / regras de agente) gerados a partir do arquivo base.
* **Na prática:** A IA gera tanto *Skills* específicas do domínio/stack do projeto (padrões de banco, contratos de API, arquitetura de camadas) quanto *Skills* universais de engenharia que toda IA da equipe deve seguir em qualquer card:
  * **Skill de Fluxo de CI e Git:** Padrão de *commits*, nomenclatura de *branches*, verificações de *linter*/análise estática e critérios obrigatórios antes de concluir uma entrega.
  * **Skill de Testes Automatizados:** Exigência de criação e execução de testes unitários e de integração cobrindo os cenários positivos, negativos e de borda da tarefa.

#### 2.2. Protocolo de Contenção para Falhas Preexistentes e Testes Quebrados
* **O que é:** Uma diretriz crítica de segurança que define exatamente como o agente de IA deve agir ao encontrar testes falhando ou bugs que **não foram introduzidos pela tarefa atual**.
* **Na prática:** Sem essa regra, agentes de IA tendem a tomar duas atitudes destrutivas: alterar código fora do escopo do card (gerando conflitos com outros desenvolvedores) ou enfraquecer/apagar testes antigos para forçar o *build* a passar. A *Skill* determina um protocolo rígido:
  1. **Isolamento de Causa:** O agente valida se a falha decorre das alterações do card atual ou se já existia na *branch* base.
  2. **Proibição de Alteração Fora de Escopo:** Se o erro não pertence ao card, o agente **não corrige** o código alheio nem altera o teste existente.
  3. **Registro e Bloqueio Controlado:** O agente documenta o teste quebrado, o *stack trace* e o arquivo afetado em um relatório de incidente técnico (ou marca a tarefa como bloqueada por dependência externa) e segue estritamente dentro da fronteira da sua tarefa.

---

### Seção 3: Fatiamento Atômico e Geração de Backlog Autossuficiente
*Foco: Decompor o projeto em unidades de trabalho isoladas para execução paralela sem colisões entre desenvolvedores e agentes.*

#### 3.1. Decomposição por Isolamento Máximo de Contexto
* **O que é:** Solicitação direta à IA para fatiar todo o escopo do projeto em tarefas atômicas, desenhadas para minimizar o acoplamento entre cards executados simultaneamente por diferentes programadores.
* **Na prática:** Cada tarefa é recortada em torno de uma fronteira clara (uma entidade, um caso de uso, um adaptador ou uma tela específica), evitando que dois desenvolvedores modifiquem os mesmos arquivos críticos ao mesmo tempo.

#### 3.2. Cards Autossuficientes (*Zero-Exploration Tasks*) e Grafo de Dependências
* **O que é:** Enriquecimento estrutural da descrição de cada tarefa para que o card carregue todo o contexto necessário à sua execução.
* **Na prática:** Cada card gerado para o quadro Kanban (Trello ou equivalente) contém:
  * **Contexto Embutido:** Caminhos exatos dos arquivos a criar/editar, contratos de entrada/saída, regras de negócio aplicáveis e critérios de aceite — evitando que a IA gaste tokens explorando o código-fonte além do estritamente necessário.
  * **Mapeamento Explícito de Dependências:** Apontamento claro de quais cards são pré-requisitos (`Blocked by`) e quais são desbloqueados após sua conclusão (`Blocks`), permitindo ordenar a fila de execução paralela da equipe com segurança.

---

### Saída da Fase III (Entregável)
Ao final da **Fase III**, o projeto possui:
1. O `MASTER_SPEC.md` (humano) e o `AI_CONTEXT.min.md` (otimizado para IA/tokens).
2. O pacote completo de **Skills de Governança** (arquitetura, CI, testes e protocolo de contenção de falhas).
3. Um **quadro Kanban populado com cards atômicos, autossuficientes e ordenados por dependência**, pronto para distribuição imediata entre os desenvolvedores.

---

## Fase IV: Execução Paralela, Auditoria Técnica e QA Híbrido (EAQH)

**Objetivo:** Materializar o código em paralelo sem conflitos de integração, validar a conformidade técnica e funcional por meio de agentes especializados e garantir a excelência visual e de experiência através de revisão humana. Ao final desta fase, o sistema entra em produção e o fluxo torna-se contínuo para evolução e manutenção.

---

### Seção 1: Execução Paralela Governada e Consciência de Estado (`DEV` vs. `PROD`)
*Foco: Permitir que múltiplos desenvolvedores operem simultaneamente com seus próprios agentes de IA mantendo total compatibilidade de código e segurança operacional sobre os dados.*

#### 1.1. Implementação Paralela Sob Contrato Único
* **O que é:** Cada desenvolvedor puxa cards isolados do quadro Kanban e atua como piloto de sua própria instância de IA (ex.: Claude Desktop / Claude Code).
* **Na prática:** Como todos os agentes da equipe carregam o mesmo `AI_CONTEXT.min.md` e obedecem às mesmas *Skills* de governança, o código gerado por diferentes programadores em máquinas separadas encaixa-se perfeitamente na integração — mantendo a mesma nomenclatura, arquitetura de camadas, tratamento de erros e padrões de banco.

#### 1.2. Revisão Técnica Agêntica com Orientação Humana
* **O que é:** Camada de auditoria de código antes da aprovação da tarefa.
* **Na prática:** Um agente revisor, carregado com as especificações técnicas mais profundas do projeto e guiado pelo arquiteto humano, audita o código produzido contra os contratos do card, verifica aderência às *Skills* (desacoplamento, segurança, *multitenancy*) e valida se não houve extrapolação de escopo.

#### 1.3. Regra de Consciência de Ciclo de Vida (Pré-Produção vs. Produção)
* **O que é:** Declaração explícita e obrigatória no contexto global da IA informando o estado atual do ambiente do sistema.
* **Na prática:** O comportamento destrutivo ou evolutivo dos agentes é condicionado ao estágio do projeto:
  * **Estado de Desenvolvimento Inicial (`PRE-PROD`):** A IA tem permissão para editar arquivos de migração (*migrations*) existentes, reconstruir o esquema do banco do zero (*fresh/reset*) e descartar massas de dados fictícias para acelerar a modelagem.
  * **Estado de Produção (`PROD`):** A IA é estritamente proibida de alterar migrações já aplicadas ou executar comandos destrutivos de banco. Qualquer evolução estrutural exige obrigatoriamente a criação de **novas migrações incrementais e seguras**, preservando a integridade dos dados reais dos clientes.

---

### Seção 2: Fluxo de QA Híbrido e Regra de Não-Intervenção
*Foco: Dividir a garantia de qualidade entre o que é determinístico (máquina) e o que é sensorial/cognitivo (humano), mantendo total rastreabilidade das falhas.*

#### 2.1. Agente de QA Determinístico (Camada Funcional Básica)
* **O que é:** Um agente especializado e dedicado exclusivamente à verificação objetiva de funcionamento do sistema.
* **Na prática:** Recebendo o máximo de contexto sobre os fluxos esperados, este agente executa verificações determinísticas: valida se o carregamento de telas ocorre sem erros de console/servidor, se os fluxos de criação, leitura, edição e exclusão (CRUD) persistem corretamente e se as regras básicas de validação respondem conforme especificado.

#### 2.2. QA Humano Sensorial e de Experiência (Camada UX/UI)
* **O que é:** Inspeção humana focada naquilo que modelos de linguagem e automações não avaliam com sensibilidade estética e ergonômica.
* **Na prática:** O avaliador humano testa a fluidez da jornada do usuário, a ergonomia da interface, o alinhamento visual, a legibilidade, a harmonia de cores e a responsividade real nos dispositivos previstos na Fase I.

#### 2.3. Regra de Ouro do QA: Diagnóstico Puro (Proibição de Correção Direta)
* **O que é:** Separação absoluta entre o papel de encontrar defeitos e o papel de corrigir código.
* **Na prática:** O agente de QA **nunca deve tentar corrigir** uma falha encontrada durante os testes. Tentar consertar bugs dentro da sessão de QA contamina o contexto e gera alterações fora do fluxo rastreável. Toda inconsistência identificada — seja pelo agente de QA determinístico, seja pelo QA humano — é convertida em um **novo card detalhado no quadro Kanban** (contendo passos de reprodução, comportamento esperado, comportamento observado e arquivos relacionados), entrando na fila oficial para resolução disciplinada.

---

### Seção 3: Ciclo Contínuo de Evolução
*Foco: Sustentação do sistema após a entrada em produção.*

Um software em operação nunca está definitivamente concluído. Após o lançamento inicial, novas demandas de clientes, ajustes regulatórios, melhorias de UX ou correções apontadas pelo QA retroalimentam esta mesma metodologia: passam pela análise de impacto na realidade e topologia (Fase I), blindagem estrutural (Fase II), atualização do documento base/minificação e fatiamento em cards isolados (Fase III) e execução governada em modo `PROD` (Fase IV).
