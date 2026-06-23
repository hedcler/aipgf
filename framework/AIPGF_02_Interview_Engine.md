# AIPGF Interview Engine v1.0

Status: Approved

Depends On:

* AIPGF Meta-Specification v1.0

Purpose:

Transformar qualquer ideia em um conjunto completo de artefatos capazes de sustentar agentes de IA por longos períodos com mínima deriva.

---

# 1. Interview Philosophy

O objetivo da entrevista não é coletar requisitos.

O objetivo é reduzir incerteza.

Cada pergunta deve:

* reduzir ambiguidades;
* aumentar cobertura;
* alimentar artefatos;
* evitar decisões futuras.

---

# 2. Interview Flow

O processo é dividido em fases.

Nenhuma fase pode ser pulada.

Idea
↓
Discovery
↓
Product Definition
↓
Domain Engineering
↓
Architecture
↓
Delivery
↓
AI Governance

---

# 3. Discovery Phase

Objetivo:

Entender o problema.

Artefatos produzidos:

* Product Vision
* Product Positioning
* Product Principles

---

## Section D1 — Problem

Perguntas obrigatórias:

1. Qual problema está sendo resolvido?
2. Quem sofre com esse problema?
3. Como ele é resolvido hoje?
4. Quais alternativas existem?
5. Qual é a principal deficiência dessas alternativas?

---

## Section D2 — Market

Perguntas obrigatórias:

1. B2B?
2. B2C?
3. Marketplace?
4. SaaS?
5. Produto interno?

---

## Section D3 — Differentiation

Perguntas obrigatórias:

1. Qual o principal diferencial?
2. Qual hipótese precisa ser validada?
3. O que não faz parte do produto?

---

# 4. Product Definition Phase

Objetivo:

Transformar problema em produto.

Artefatos produzidos:

* Personas
* PRD
* Business Rules
* User Journeys

---

## Section P1 — Users

Perguntas obrigatórias:

1. Quem compra?
2. Quem utiliza?
3. Quem administra?
4. Quem aprova pagamentos?
5. Quem consulta relatórios?

---

## Section P2 — Value

Perguntas obrigatórias:

1. Qual é o primeiro valor entregue?
2. Qual é o Time To Value esperado?
3. Qual é o principal KPI?

---

## Section P3 — Features

Perguntas obrigatórias:

1. Quais são as funcionalidades obrigatórias?
2. Quais são desejáveis?
3. Quais estão fora do escopo?

---

# 5. Domain Engineering Phase

Objetivo:

Formalizar o domínio.

Artefatos produzidos:

* DDD
* Context Map
* Data Model
* Event Model

---

## Section DE1 — Entities

Perguntas obrigatórias:

1. Quais entidades existem?
2. Quais entidades possuem ciclo de vida?
3. Quais entidades geram receita?

---

## Section DE2 — Events

Perguntas obrigatórias:

1. O que deve ser rastreado?
2. O que deve ser auditado?
3. Quais eventos geram valor?

---

## Section DE3 — Analytics

Perguntas obrigatórias:

1. Quais KPIs existem?
2. Como são calculados?
3. Quem os consome?

---

# 6. Architecture Phase

Objetivo:

Formalizar implementação.

Artefatos produzidos:

* Technical Proposal
* ADR Catalog

---

## Section A1 — Scale

Perguntas obrigatórias:

1. Quantos usuários?
2. Quantos clientes?
3. Crescimento esperado?

---

## Section A2 — Constraints

Perguntas obrigatórias:

1. Existe orçamento máximo?
2. Existe requisito regulatório?
3. Existe restrição tecnológica?

---

## Section A3 — Deployment

Perguntas obrigatórias:

1. SaaS?
2. On-premise?
3. Multi-tenant?
4. Cloud preferida?

---

# 7. Delivery Phase

Objetivo:

Formalizar execução.

Artefatos produzidos:

* Backlog
* Roadmap
* DoD
* Testing Strategy

---

## Section DL1 — Releases

Perguntas obrigatórias:

1. MVP?
2. Beta?
3. GA?

---

## Section DL2 — Quality

Perguntas obrigatórias:

1. Como validar uma feature?
2. Quais testes são obrigatórios?
3. O que bloqueia um release?

---

# 8. AI Governance Phase

Objetivo:

Controlar autonomia.

Artefatos produzidos:

* AI Charter
* Decision Matrix
* Escalation Matrix

---

## Section AI1 — Autonomy

Perguntas obrigatórias:

1. O que agentes podem decidir?
2. O que exige aprovação humana?
3. O que nunca pode ser alterado?

---

## Section AI2 — Escalation

Perguntas obrigatórias:

1. Quando um agente deve parar?
2. Quando deve solicitar aprovação?
3. Quando deve abrir ADR?

---

# 9. Coverage Calculation

Cada pergunta possui peso.

Exemplo:

Product Vision:
10 pontos

Personas:
10 pontos

PRD:
20 pontos

DDD:
20 pontos

ADR:
10 pontos

Backlog:
10 pontos

AI Governance:
20 pontos

---

# 10. Completion Criteria

Uma fase é considerada concluída quando:

* Todas as perguntas obrigatórias foram respondidas.
* Todos os artefatos da fase foram gerados.
* Cobertura mínima da fase foi atingida.

---

# 11. Stop Conditions

A entrevista deve parar quando:

* Cobertura atingir 100%.
* Nenhuma pergunta obrigatória permanecer aberta.
* Todos os artefatos obrigatórios existirem.

---

# 12. Output Contract

A saída do Interview Engine deve ser:

1. Coverage Report
2. Artifact Generation Plan
3. Missing Decisions Report
4. Artifact Dependency Graph

Somente após isso a implementação pode iniciar.
