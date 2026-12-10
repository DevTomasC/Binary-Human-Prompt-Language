# Contribuindo

## Fluxo
1. Abra uma issue descrevendo a mudança (sintaxe nova exige justificativa: qual ambiguidade resolve?).
2. Branch a partir de `master`: `feat/…`, `fix/…`, `docs/…`.
3. Commits no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/) (`feat:`, `fix:`, `docs:`, `refactor:`).
4. Atualize `CHANGELOG.md` e, se tocar na sintaxe, `spec/` **e** `tests/conformance/`.

## Regras da linguagem
- Um símbolo = uma função. Não sobrecarregue operadores existentes.
- Mudança incompatível exige nova versão maior em `spec/` (`spec/v3/`); nunca edite uma versão publicada de forma incompatível.
- Toda regra normativa usa MUST/SHOULD/MAY (RFC 2119) e tem pelo menos um caso de conformidade.

## Agentes
- Um agente por arquivo em `agents/<categoria>/`, seguindo o template em [agents/README.md](agents/README.md).
- Sem duplicatas: variações viram parâmetro ou novo agente com propósito distinto.

## Dados
Não inclua nomes reais, e-mails ou dados internos de terceiros em exemplos. Use dados fictícios.
