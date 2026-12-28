# DAX Industrial KPIs

Biblioteca de fórmulas DAX voltadas para análise de eficiência produtiva, rendimento de matéria-prima e comparação mês a mês (MoM) no Power BI.

## Fórmulas incluídas

### 1. Eficiência Média Ponderada
Evita a distorção da média simples quando os lotes possuem volumes diferentes:
```dax
Eficiencia Ponderada =
DIVIDE(
    SUMX(fProducao, fProducao[Eficiencia] * fProducao[Volume]),
    SUM(fProducao[Volume]),
    0
)
```

### 2. Variação Percentual Mês a Mês (MoM)
```dax
Variacao MoM % =
VAR ValorAtual = [Eficiencia Ponderada]
VAR ValorAnterior = CALCULATE([Eficiencia Ponderada], DATEADD(dCalendario[Data], -1, MONTH))
RETURN
    DIVIDE(ValorAtual - ValorAnterior, ValorAnterior, 0)
```

### 3. Rendimento de Matéria-Prima (Normal vs. Complemento)
```dax
Consumo Medio por Peca =
DIVIDE(
    SUM(fConsumo[QuantidadeKG]),
    SUM(fProducao[PecasCortadas]),
    0
)
```

## Licença
Distribuído sob a licença MIT.
