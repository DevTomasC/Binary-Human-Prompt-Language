# Conformidade BHPL v2

Cada caso em `v2/*.md` define **entrada**, **saída esperada** e a **regra da spec** que verifica. Execute com o `interpreter-prompt.md` como system prompt e compare manualmente (harness automatizado está no roadmap).

| Caso | Regra |
|---|---|
| [01-context-replace](v2/01-context-replace.md) | `@ct` substitui, `@ct+` acrescenta |
| [02-constraint-precedence](v2/02-constraint-precedence.md) | `$` vence ações |
| [03-pipeline-abort](v2/03-pipeline-abort.md) | Falha interrompe `>>` |
| [04-invalid-input](v2/04-invalid-input.md) | Entrada fora da sintaxe → erro mínimo |
| [05-res-n](v2/05-res-n.md) | `@res:N` = exatamente N linhas |
