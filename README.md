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

## Visão Geral da Metodologia (As 4 Fases)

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

1. **Fase I — Engenharia de Realidade e Topologia (ERT):** Investigação forense do negócio, compliance regulatório, contingências físicas (offline/energia), auditoria de hardware/periféricos e calibragem poliglota de ecossistema e infraestrutura.
2. **Fase II — Arquitetura Estrutural e Design Evolutivo (AEDE):** Blindagem interna via granularidade estratégica de entidades, estratégia explícita de *multi-tenancy*, abstração de serviços externos por interfaces/*adapters* e padrões rígidos de engenharia.
3. **Fase III — Compilação de Contexto, Governança Agêntica e Fatiamento Atômico (CCGA):** Consolidação do `MASTER_SPEC.md` (humano) e compilação para `AI_CONTEXT.min.md` (minificação semântica para economia de tokens), diretrizes de navegação por AST/RTK, geração de *Skills* invioláveis e fatiamento em cards autossuficientes (*Zero-Exploration Tasks*).
4. **Fase IV — Execução Paralela, Auditoria Técnica e QA Híbrido (EAQH):** Codificação paralela sob contrato único, consciência de estado (`PRE-PROD` vs. `PROD`), auditoria agêntica guiada por humano e QA dividido entre agente determinístico (diagnóstico puro, proibido de alterar código) e QA humano sensorial (UX/UI).

---

## Estrutura do Repositório

* **[Especificação Completa (Português)](./SCAD_PT.md)** — Documento detalhado com todas as 4 fases, seções e critérios de saída.
* **[Full Specification (English)](./SCAD_EN.md)** — Complete English specification of the SCAD methodology.
* **[`/templates`](./templates)** — Artefatos prontos para aplicar o SCAD imediatamente em seus projetos:
  * [`MASTER_SPEC.template.md`](./templates/MASTER_SPEC.template.md) — Modelo da Fonte Única da Verdade (Fases I e II).
  * [`AI_CONTEXT.min.template.md`](./templates/AI_CONTEXT.min.template.md) — Exemplo prático (Antes vs. Depois) e template de minificação semântica para IA.
  * [`TASK_CARD.template.md`](./templates/TASK_CARD.template.md) — Modelo padrão de card atômico autossuficiente com contratos embutidos e grafo de dependências (`Blocked By` / `Blocks`).
  * [`skills/containment-protocol.md`](./templates/skills/containment-protocol.md) — *Skill* obrigatória proibindo a IA de alterar testes quebrados preexistentes fora de escopo.
  * [`skills/lifecycle-state.md`](./templates/skills/lifecycle-state.md) — *Skill* de governança de banco de dados e migrações (`PRE-PROD` vs. `PROD`).
  * [`skills/token-efficiency.md`](./templates/skills/token-efficiency.md) — *Skill* de economia de tokens exigindo navegação por AST/grafos e compressão de saída (RTK).

---

## Como Começar em 5 Passos

1. **Copie a pasta `/templates`** para a raiz do seu projeto (ou configure-a no diretório de regras/skills do seu agente de IA, como `.claude/` ou `.cursor/`).
2. **Preencha o `MASTER_SPEC.md`** conduzindo as investigações das Fases I e II antes de abrir o editor de código.
3. **Compile o `AI_CONTEXT.min.md`** utilizando o prompt de minificação semântica incluído em `AI_CONTEXT.min.template.md`.
4. **Fatie o backlog** em cards isolados usando o `TASK_CARD.template.md`, apontando explicitamente dependências e arquivos permitidos.
5. **Execute em paralelo** garantindo que todos os agentes da equipe carreguem o `AI_CONTEXT.min.md` e as *Skills* de governança.

---

## Como Citar Este Trabalho

Se você utilizar ou adaptar o **SCAD (*Spec-Compiled Agentic Development*)** em seus projetos, artigos ou ferramentas, por favor mantenha a atribuição conforme a licença Apache 2.0:

> **Allan, Beny (2026).** *SCAD — Spec-Compiled Agentic Development: A Deterministic Methodology for Multi-Agent AI Software Engineering.* Disponível em: `https://github.com/[seu-usuario]/scad-methodology`

# SCAD — Spec-Compiled Agentic Development

**Author:** Beny Allan  
**Version:** 1.0 (November 2026)  
**License:** Apache License 2.0 (See the [LICENSE](./LICENSE) file for details)

> **Summary:** An end-to-end software engineering methodology designed to eliminate hallucinations, integration conflicts, and token waste in AI-assisted team software development.

---

## The Problem SCAD Solves

When two or more developers work in parallel using AI agents (such as Claude Desktop, Claude Code, or Cursor) without a rigorous prior governance layer, **context divergence** occurs: each AI session makes different micro-decisions regarding architecture, data modeling, naming conventions, and error handling. When it comes time to integrate the code, the pieces do not fit together.

**SCAD (*Spec-Compiled Agentic Development*)** solves this bottleneck by reversing the traditional workflow: instead of trying to align the code after it has been generated by AI, **we compile and minimize business reality, physical constraints, and internal architecture before the first line of code is written**.

---

## Methodology Overview (The 4 Phases)

```mermaid
flowchart TD
    subgraph F1 ["Phase I: Reality and Topology Engineering (RTE)"]
        S1_1["1.1 Investigative Domain Immersion"] --> S1_2["1.2 Physical Infrastructure and Edge Audit"]
        S1_2 --> S1_3["2.1 Polyglot Ecosystem Selection"]
        S1_3 <-->|"Calibration Loop"| S1_4["2.2 Topological Refinement and Trade-offs"]
    end

    subgraph F2 ["Phase II: Structural Architecture and Evolutionary Design (SAED)"]
        S2_1["1.1 Entity Granularity and Decoupling"] --> S2_2["1.2 Multi-Tenancy Strategy"]
        S2_2 --> S2_3["2.1 External Service Abstraction (Interfaces/Adapters)"]
        S2_3 --> S2_4["2.2 Engineering Standards and Maintainability"]
    end

    subgraph F3 ["Phase III: Context Compilation, Governance, and Task Decomposition (CCGTD)"]
        S3_1["1.1 MASTER_SPEC.md -> AI_CONTEXT.min.md"] --> S3_2["1.2 Token Efficiency Guidelines (AST / RTK)"]
        S3_2 --> S3_3["2.1 Skill Generation (CI, Testing, Architecture)"]
        S3_3 --> S3_4["2.2 Pre-existing Failure Containment Protocol"]
        S3_4 --> S3_5["3.1 & 3.2 Self-contained Cards and Dependency Graph"]
    end

    subgraph F4 ["Phase IV: Parallel Execution, Auditing, and Hybrid QA (PEHA)"]
        S4_1["1.1 Parallel Execution Under a Single Contract"] --> S4_2["1.2 Agentic Auditing + Human Guidance"]
        S4_2 --> S4_3["2.1 Deterministic Agentic QA"]
        S4_3 --> S4_4["2.2 Human Sensory QA (UX/UI)"]
        S4_4 -->|"Failures become new cards"| S3_5
        S4_4 -->|"Continuous Production (DEV vs PROD)"| F1
    end

    F1 --> F2 --> F3 --> F4
```

1. **Phase I — Reality and Topology Engineering (RTE):** Forensic business investigation, regulatory compliance, physical contingencies (offline operation/power outages), hardware/peripheral auditing, and polyglot ecosystem and infrastructure calibration.

2. **Phase II — Structural Architecture and Evolutionary Design (SAED):** Internal safeguards through strategic entity granularity, an explicit *multi-tenancy* strategy, external service abstraction through interfaces/*adapters*, and strict engineering standards.

3. **Phase III — Context Compilation, Agentic Governance, and Atomic Task Decomposition (CCGTD):** Consolidation of `MASTER_SPEC.md` (human-readable) and compilation into `AI_CONTEXT.min.md` (semantic minification for token efficiency), AST/RTK navigation guidelines, generation of inviolable *Skills*, and decomposition into self-contained cards (*Zero-Exploration Tasks*).

4. **Phase IV — Parallel Execution, Technical Auditing, and Hybrid QA (PEHA):** Parallel coding under a single contract, lifecycle awareness (`PRE-PROD` vs. `PROD`), human-guided agentic auditing, and QA divided between a deterministic agent (diagnosis only, prohibited from modifying code) and human sensory QA (UX/UI).

---

## Repository Structure

- **[Complete Specification (Portuguese)](./SCAD_PT.md)** — Detailed document covering all 4 phases, sections, and exit criteria.
- **[Full Specification (English)](./SCAD_EN.md)** — Complete English specification of the SCAD methodology.
- **[`/templates`](./templates)** — Ready-to-use artifacts for immediately applying SCAD to your projects:
  - [`MASTER_SPEC.template.md`](./templates/MASTER_SPEC.template.md) — Single Source of Truth template (Phases I and II).
  - [`AI_CONTEXT.min.template.md`](./templates/AI_CONTEXT.min.template.md) — Practical example (Before vs. After) and semantic minification template for AI.
  - [`TASK_CARD.template.md`](./templates/TASK_CARD.template.md) — Standard template for self-contained atomic task cards with embedded contracts and a dependency graph (`Blocked By` / `Blocks`).
  - [`skills/containment-protocol.md`](./templates/skills/containment-protocol.md) — Mandatory *Skill* prohibiting AI from modifying pre-existing broken tests outside the assigned scope.
  - [`skills/lifecycle-state.md`](./templates/skills/lifecycle-state.md) — Database and migration governance *Skill* (`PRE-PROD` vs. `PROD`).
  - [`skills/token-efficiency.md`](./templates/skills/token-efficiency.md) — Token efficiency *Skill* requiring AST/graph navigation and output compression (RTK).

---

## Getting Started in 5 Steps

1. **Copy the `/templates` folder** to your project's root directory (or configure it in your AI agent's rules/skills directory, such as `.claude/` or `.cursor/`).
2. **Fill out `MASTER_SPEC.md`** by conducting the investigations described in Phases I and II before opening the code editor.
3. **Compile `AI_CONTEXT.min.md`** using the semantic minification prompt included in `AI_CONTEXT.min.template.md`.
4. **Break down the backlog** into isolated cards using `TASK_CARD.template.md`, explicitly specifying dependencies and permitted files.
5. **Execute in parallel**, ensuring that all agents on the team load `AI_CONTEXT.min.md` and the governance *Skills*.

---

## How to Cite This Work

If you use or adapt **SCAD (*Spec-Compiled Agentic Development*)** in your projects, articles, or tools, please preserve attribution in accordance with the Apache 2.0 License:

> **Allan, Beny (2026).** *SCAD — Spec-Compiled Agentic Development: A Deterministic Methodology for Multi-Agent AI Software Engineering.* Available at: `https://github.com/[your-username]/scad-methodology`
