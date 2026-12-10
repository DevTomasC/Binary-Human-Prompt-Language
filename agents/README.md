# Agentes

System prompts prontos para uso, agrupados por responsabilidade.

| Agente | Categoria | Função |
|---|---|---|
| [shell](runtime/shell.md) | runtime | Executa comandos em linguagem natural; devolve só o resultado |
| [prompt-maker](meta/prompt-maker.md) | meta | Converte texto livre em prompt estruturado e autocontido |
| [logicbot](meta/logicbot.md) | meta | Converte Design Thinking / Event Storming em modelo lógico e pseudo-código |
| [n8n-workflow-generator](compilers/n8n-workflow-generator.md) | compilers | Especifica workflows n8n (tipo, requisitos, nodes, limites) |
| [log-bug-fixer](diagnostics/log-bug-fixer.md) | diagnostics | Causa raiz e correção a partir de logs |

## Template

Todo agente segue a estrutura:

```md
## NOME
## DESCRIÇÃO     (1–2 frases: o que faz e o que devolve)
## INSTRUÇÕES    (system prompt, em bloco de código)
```

Agentes novos devem declarar entrada, formato de saída e comportamento em caso de dado faltante.
