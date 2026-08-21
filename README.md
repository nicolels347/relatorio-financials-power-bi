# 📊 Relatório Financials — Power BI

![Status](https://img.shields.io/badge/status-concluído-2AA775)
![Power BI](https://img.shields.io/badge/Power%20BI-dashboard-F2C811?logo=powerbi&logoColor=black)
![DIO](https://img.shields.io/badge/DIO-desafio%20de%20projeto-2878F0)

## 📌 Sobre o projeto

Projeto desenvolvido para o desafio de criação de um **relatório mais elaborado com a sample Financials do Power BI**, da formação Power BI Analyst da DIO. A solução apresenta duas páginas, estrutura padronizada, botões de navegação, segmentadores, indicadores e botões para alternância de visuais.

## 🎯 Objetivos atendidos

- Estrutura visual definida e consistente;
- Botões laterais para navegação entre páginas;
- Segmentadores de Ano, País e Segmento;
- Indicadores de vendas, lucro, unidades, descontos e margem;
- Botões de seleção para alternar Vendas e Lucro no mesmo espaço visual;
- Primeira página executiva e segunda página analítica;
- Arquivos e documentação preparados para publicação no GitHub.

## 🖼️ Página 1 — Painel Executivo

Visão gerencial com indicadores, evolução mensal, desempenho por produto, participação por país e lucro por segmento.

![Página 1](pagina-1-painel-executivo.png)

## 🖼️ Página 2 — Análise Detalhada

Detalhamento de vendas e lucro por produto, descontos por faixa, lucro por país e ano e margem por segmento.

![Página 2](pagina-2-analise-detalhada.png)

## 🧭 Navegação e interatividade

| Recurso | Função |
|---|---|
| Botão `01 — Visão geral` | Navega para a primeira página |
| Botão `02 — Detalhes` | Navega para a segunda página |
| Segmentador Ano | Filtra os dados por ano |
| Segmentador País | Filtra os dados por país |
| Segmentador Segmento | Filtra os dados por segmento |
| Botões Vendas/Lucro | Alternam o indicador apresentado no gráfico principal |

## 📐 Medidas DAX sugeridas

```DAX
Total Vendas = SUM('Financial Sample'[Sales])
Total Lucro = SUM('Financial Sample'[Profit])
Total Unidades = SUM('Financial Sample'[Units Sold])
Total Descontos = SUM('Financial Sample'[Discounts])
Margem de Lucro = DIVIDE([Total Lucro], [Total Vendas], 0)
```

## 📁 Arquivos do projeto

- `Financial Sample.xlsx` — base utilizada;
- `pagina-1-painel-executivo.png` — primeira página;
- `pagina-2-analise-detalhada.png` — segunda página;
- `INSTRUCOES-POWER-BI.txt` — montagem no Power BI Desktop;
- `README.md` — documentação completa.

## 🚀 Publicação

Após concluir o arquivo no Power BI Desktop, publique em **Página Inicial > Publicar**, selecione o workspace no Power BI Service e adicione o link do relatório abaixo.

**Link do relatório publicado:** adicionar após a publicação no Power BI Service.

## 🔗 Referência

- [Repositório e base de dados da expert](https://github.com/julianazanelatto/power_bi_analyst)

## 👩‍💻 Autora

**Nicole Lopes**  
Projeto acadêmico desenvolvido para a formação Power BI Analyst — DIO.
