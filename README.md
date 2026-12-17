<p align="center"><b>Português</b> · <a href="README.en.md">English</a></p>

# Ocupação de refeitórios

<img src="https://img.shields.io/badge/tipo-estudo_de_caso-a371f7?style=flat-square&labelColor=0d1117" alt="tipo: estudo de caso">

> [!NOTE]
> Este repositório é um estudo de caso. O código pertence à organização onde foi desenvolvido; aqui estão escopo, arquitetura e aprendizados, com dados fictícios.

## O problema

Havia fila nos refeitórios em alguns horários, mas ninguém sabia ao certo quando e quanto. Faltava uma visão por horário para decidir a liberação das equipes para o almoço.

## A solução

- Pipeline em Python que lê os registros de entrada exportados e valida o formato, apontando inconsistências e duplicidades
- Conta as entradas por faixa de 15 minutos, por dia e por refeitório, e gera o mapa de calor
- Estima a demanda por lugares com cenários de permanência e compara com a capacidade de cada refeitório
- Aponta as faixas que exigem atenção e as janelas de menor movimento para testar
- Gera um relatório HTML e uma planilha, com uma rotina para atualizar dia a dia

## Como funciona

```mermaid
flowchart LR
  A[Registros de entrada exportados] --> B[Parser + validação]
  B --> C[Entradas por faixa de 15 min]
  C --> D[Mapa de calor]
  C --> E[Demanda estimada x capacidade]
  D --> F[Relatório HTML + planilha]
  E --> F
```

## Resultados

- Visão clara dos picos por horário e por refeitório
- Base para decidir liberação gradual e janelas alternativas, em vez de liberação coletiva no pico
- Limites da análise explícitos no próprio relatório: entradas não são pessoas simultâneas

## Privacidade e LGPD

O relatório só mostra contagens agregadas por faixa de horário, dia e refeitório. Nenhuma pessoa é identificada. Os registros individuais não aparecem no relatório.

## Telas (dados fictícios)

<img src="docs/01-heatmap.png" width="100%" alt="Mapa de calor de entradas por faixa de 15 minutos">

<sub>Mapa de calor de entradas por faixa de 15 minutos</sub>

<img src="docs/02-capacidade.png" width="100%" alt="Pico diário estimado comparado com a capacidade">

<sub>Pico diário estimado comparado com a capacidade</sub>

## Stack

`Python` · `Visualização de dados` · `HTML` · `Excel`
