# Pipeline interrompe na falha

**Regra:** §3 — falha em >> interrompe o pipeline

## Entrada
```bhpl
>>ler arquivo inexistente.txt >>resumir conteúdo
```

## Esperado
Erro acionável na etapa 1; a etapa 2 **não** é executada.
