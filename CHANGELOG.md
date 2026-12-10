# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).

## [Não lançado]

### Adicionado
- `spec/v2/SPECIFICATION.md`: especificação de referência com gramática EBNF, precedência e modelo de erros.
- `docs/ARCHITECTURE.md`, `CONTRIBUTING.md`, `agents/README.md`.
- Casos de conformidade em `tests/conformance/v2/` e exemplos em `examples/v2/`.
- `.editorconfig` e `.gitattributes`.

### Alterado
- Reorganização: `syntax/` → `spec/`; `tests/v1` → `examples/v1` (eram exemplos, não testes).
- `LICENSE` movido para a raiz e normalizado para o texto MIT padrão.
- `README.md` movido para a raiz e reescrito.
- `agents/runtime/workflow-maker.md` → `agents/compilers/n8n-workflow-generator.md`.
- `syntax.v2.md` renomeado para `interpreter-prompt.md` (é um system prompt, não a spec).

### Removido
- `agents/runtime/open-shell.md` (duplicata byte a byte de `shell.md`).
- `docs/project-map.md` (desatualizado e com markup quebrado).

## [0.1.0] — 2025-05
- Sintaxe v1 e primeira versão da v2; primeiros agentes e exemplos.
