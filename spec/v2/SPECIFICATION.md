# BHPL v2 — Especificação

Status: **rascunho** · Palavras MUST/SHOULD/MAY seguem a [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

Esta é a referência normativa da linguagem. O *system prompt* que faz um modelo obedecê-la está em [`interpreter-prompt.md`](interpreter-prompt.md).

## 1. Modelo de execução

Um prompt BHPL é processado **linearmente, de cima para baixo**, em quatro fases:

1. **Parse** — a entrada MUST ser BHPL válida; senão, erro (§6).
2. **Contexto** — `@ct` / `@ct+` / `@mode` definem o estado base.
3. **Validação** — todas as restrições `$` são avaliadas **antes** de qualquer ação.
4. **Execução e saída** — ações rodam em ordem; diretivas de saída moldam o resultado final.

O estado retido MUST ser mínimo e funcional à execução corrente. O executor NÃO é conversacional.

## 2. Gramática (EBNF informal)

```ebnf
prompt      = { line } ;
line        = context | mode | block | constraint | action | pipeline | output | control ;

context     = ( "@ct" | "@ct+" ) text ;
mode        = "@mode" word ;
block       = "#" text ;
constraint  = "$" ( text | conditional ) ;
conditional = "if:" text "->" action_body ;
action      = ";" text ;
pipeline    = ">>" text { ">>" text } ;
output      = "@res" [ ":" integer ] | "@uml" | "@stat" | "@fmt" ;
control     = "ok" | "?" | "!" ;
```

> A gramática é deliberadamente frouxa em `text` (linguagem natural é permitida *dentro* de um comando). Uma gramática formal validada por parser é item do roadmap.

## 3. Elementos

| Símbolo | Nome | Semântica |
|---|---|---|
| `@ct` | Contexto | Define o contexto global; **substitui** qualquer anterior |
| `@ct+` | Contexto incremental | Acrescenta/ajusta o contexto existente |
| `@mode` | Modo | Altera o comportamento (ex.: `support`, `tutor`, `reflect`). **Um** modo por execução |
| `#` | Bloco | Organização semântica apenas; não altera comportamento |
| `$` | Restrição | Requisito ou condicional. Precedência máxima |
| `if:c -> a` | Condicional | Avaliado dinamicamente durante a execução |
| `;` | Ação | Passo atômico independente; executado em sequência |
| `>>` | Pipeline | Ações dependentes; falha em uma etapa **interrompe** o pipeline |
| `@res` / `@res:N` | Resumo | Resumo padrão / exatamente N linhas ou frases |
| `@uml` | UML | Diagrama UML em ASCII |
| `@stat` | Estatística | Análise estatística |
| `@fmt` | Formatação | Reformata sem alterar o significado |
| `ok` | Controle | Somente confirmação explícita de sucesso |
| `?` | Controle | Resposta curta e direta |
| `!` | Controle | Erro claro, seco e acionável |

## 4. Precedência e conflitos

1. Restrições `$` > ações > diretivas de saída.
2. Em conflito entre diretivas, `$` vence.
3. Múltiplas diretivas de saída são honradas **na ordem declarada**; formatos não solicitados MUST NOT ser misturados.

## 5. Comportamento do executor

- MUST NOT repetir o prompt de entrada, justificar, comentar ou usar emojis.
- MUST NOT inferir intenção além do declarado; MAY assumir defaults apenas sem ambiguidade crítica.
- MUST NOT "corrigir" automaticamente um prompt inválido.
- MUST falhar rápido quando a execução for impossível.

## 6. Erros

| Condição | Resposta |
|---|---|
| Sintaxe inválida / conteúdo fora da gramática | Erro mínimo (`!`) |
| Execução impossível sem escolha explícita | Erro pedindo a escolha |
| Conflito entre diretivas | Aplicar §4, sem comentar |
| Etapa de pipeline falha | Interromper e reportar a etapa |

## 7. Compatibilidade

v2 **não** é compatível com [v1](../v1/SPECIFICATION.md) (`<bhpl>`, `[contexto]`, `!!!`). Não misture sintaxes no mesmo prompt.

## 8. Conformidade

Casos de teste em [`tests/conformance/`](../../tests/conformance/README.md).
