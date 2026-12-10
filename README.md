# BHPL — Binary-Human Prompt Language

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Spec](https://img.shields.io/badge/spec-v2.0--draft-orange.svg)
![Status](https://img.shields.io/badge/status-experimental-lightgrey.svg)

**BHPL** é uma DSL compacta e determinística para escrever prompts como *programas declarativos*: contexto, restrições, ações e formato de saída ficam separados por símbolos fixos, em vez de diluídos em prosa.

```bhpl
@ct  Time de SRE; stack Kubernetes + Prometheus
@mode support

# diagnóstico
$ não executar comandos destrutivos
$ if:logs ausentes -> !
; classificar severidade do incidente
>> identificar causa raiz >> propor correção

@res:5
```

## Por que BHPL

| Problema em prompts livres        | Resposta da BHPL                                   |
|-----------------------------------|----------------------------------------------------|
| Intenção, regra e ação misturadas | Um símbolo = uma função (`@` `#` `$` `;` `>>`)      |
| Respostas imprevisíveis           | Restrições com precedência máxima; saída declarada |
| Tokens desperdiçados              | Sintaxe curta, sem cortesia nem repetição          |
| Difícil de versionar/reutilizar   | Prompts são texto estruturado, diffáveis e testáveis |
| Falhas silenciosas                | *Fail fast*: entrada inválida gera erro mínimo     |

Princípios: determinismo acima de criatividade, execução acima de explicação, ambiguidade é erro.

## Estrutura do repositório

```
spec/            Especificação da linguagem (versionada)
  v2/              SPECIFICATION.md (referência) + interpreter-prompt.md (system prompt)
  v1/              Sintaxe legada (descontinuada)
agents/          System prompts prontos, agrupados por responsabilidade
examples/        Prompts e saídas reais, por versão da spec
tests/           Casos de conformidade (entrada → saída esperada)
docs/            Arquitetura e decisões de projeto
```

Detalhes em [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Início rápido

1. Copie o conteúdo de [`spec/v2/interpreter-prompt.md`](spec/v2/interpreter-prompt.md) para o *system prompt* do seu modelo (ou use um agente de [`agents/`](agents/README.md)).
2. Envie prompts escritos em BHPL v2 conforme a [especificação](spec/v2/SPECIFICATION.md).
3. Valide o comportamento do seu modelo com os [casos de conformidade](tests/conformance/README.md).

## Status e roadmap

- [x] Sintaxe v2 definida e documentada
- [x] Agentes de referência (runtime, meta, compilers, diagnostics)
- [x] Casos de conformidade v2 (manuais)
- [ ] Gramática formal (EBNF) validada por parser de referência
- [ ] Linter/validador CLI
- [ ] Harness automatizado de conformidade multi-modelo

## Contribuindo

Veja [CONTRIBUTING.md](CONTRIBUTING.md). Mudanças notáveis em [CHANGELOG.md](CHANGELOG.md).

## Autor e licença

Criado por Tomas Fernandes Correa (maio de 2025). Licença [MIT](LICENSE).
