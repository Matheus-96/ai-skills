---
name: do-work
description: Executa desenvolvimentos de forma estruturada seguindo as fases: Contexto → Planejamento → Implementação → Commit. Usa tracer bullet + ciclos RED/GREEN iterativos antes de refatorar. Use quando o usuário pede para implementar uma feature, corrigir um bug, ou realizar qualquer desenvolvimento de software.
disable-model-invocation: true
---

# Do Work

Desenvolvimento estruturado em 4 fases obrigatórias. Não pule fases.

## Fase 1 — Contexto

Antes de qualquer código, entenda o problema completamente.

- Se o requisito for vago ou ambíguo → invoque `/grill-me`
- Se o requisito for claro → liste explicitamente:
  - O que deve ser construído
  - Critérios de aceite
  - Arquivos/módulos impactados

**Não avance para Planejamento sem ter critérios de aceite definidos.**

## Fase 2 — Planejamento

Monte um plano em fatias verticais usando **tracer bullet**:

1. **Identifique a fatia mínima**
2. **Liste as iterações seguintes**

Apresente o plano ao usuário e aguarde confirmação antes de implementar.

## Fase 3 — Implementação

Execute o plano com ciclos **RED → GREEN** repetidos para cada task, Refactor apenas no fim.


### Regras do RED

- Deve garantir comportamentos chave da aplicação (regras de negócio, comportamentos)

### Regras do GREEN

- O primeiro GREEN deve ser a implementação mais simples possível
- Não antecipe casos futuros — apenas faça o teste atual passar

### Refactor final (somente após todos os GREENs)

- Realizar code review minucioso e buscar edge cases.
- Elimine duplicação
- Melhore nomes
- Simplifique lógica
- Execute os testes após cada refactor para garantir que continuam passando

## Fase 4 — Commit

**Não use `--no-verify`**