# BHPL v1 — Sintaxe legada

> **Descontinuada.** Mantida por referência histórica. Use [v2](../v2/SPECIFICATION.md).

## Metassintaxe

| Elemento        | Função semântica                                        |
|-----------------|---------------------------------------------------------|
| `<bhpl>`        | Início do escopo da linguagem BHPL                      |
| `<dev>`         | Modo técnico: comportamento de desenvolvedor            |
| `[contexto]`    | Cenário ou perfil do usuário                            |
| `[objetivo]`    | O que deve ser gerado                                   |
| `$ restrições:` | Regras e limitações do output                           |
| `!!! formato:`  | Estrutura e ordem da resposta                           |
| `idioma &:`     | Idioma da resposta                                      |
| `{!}`           | Linguagem de programação ou tecnologia desejada         |
| `<dev+>`        | Adição/continuação lógica dentro do contexto atual      |

Exemplos: [`examples/v1/`](../../examples/v1).
