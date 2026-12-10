# Exemplo v2 — Triagem de incidente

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

Saída esperada: erro curto se não houver logs; caso contrário, severidade, causa raiz e correção resumidos em exatamente 5 linhas.
