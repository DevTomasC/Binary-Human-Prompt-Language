# Arquitetura

BHPL é organizada em camadas independentes. Cada camada depende apenas das inferiores.

```
 ┌──────────────────────────────────────────┐
 │ agents/    System prompts prontos         │  consomem a linguagem
 ├──────────────────────────────────────────┤
 │ examples/  Prompts + saídas reais         │  demonstram
 │ tests/     Casos de conformidade          │  verificam
 ├──────────────────────────────────────────┤
 │ spec/      Linguagem (versionada)         │  define
 └──────────────────────────────────────────┘
```

## Camadas

| Camada | Papel | Contrato |
|---|---|---|
| `spec/vN/SPECIFICATION.md` | Fonte normativa da sintaxe e semântica | Imutável após publicada (mudança incompatível = nova versão) |
| `spec/vN/interpreter-prompt.md` | Tradução da spec em *system prompt* | Deve refletir a spec; qualquer divergência é bug |
| `agents/<categoria>/` | Agentes de propósito específico | Template único (ver [agents/README.md](../agents/README.md)) |
| `tests/conformance/vN/` | Entrada → comportamento esperado | Todo MUST da spec tem ≥ 1 caso |
| `examples/vN/` | Casos reais, não normativos | Dados fictícios |

## Categorias de agentes

| Categoria | Responsabilidade |
|---|---|
| `runtime` | Executar entradas e devolver só o resultado |
| `meta` | Gerar/transformar prompts e modelos (prompt-maker, logicbot) |
| `compilers` | Traduzir intenção para outra representação (ex.: workflow n8n) |
| `diagnostics` | Analisar e corrigir falhas (logs, erros) |

## Decisões

- **ADR-1 — Spec separada do prompt.** O antigo `syntax.v2.md` misturava especificação e system prompt; agora cada um tem um arquivo, evitando que ajustes de redação alterem a semântica.
- **ADR-2 — Versionamento por diretório.** Versões coexistem (`spec/v1`, `spec/v2`); nada é sobrescrito.
- **ADR-3 — Exemplos ≠ testes.** O que era `tests/v1` eram pares prompt/saída ilustrativos; testes reais são casos de conformidade com resultado esperado verificável.
- **ADR-4 — Sem duplicação de agentes.** `open-shell` e `logic-shell` eram idênticos; consolidados em `runtime/shell`.

## Limitações conhecidas

Não há parser nem validador oficial; a conformidade hoje é verificada manualmente contra modelos. Ver roadmap no [README](../README.md).
