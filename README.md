# 🎵 Festival de Música: mix de ingressos, canais e calendário de lotes

Análise exploratória e estatística de **55.000 ingressos** vendidos em **48 edições de festivais (2019 a 2026)**, para ajudar uma produtora de eventos a decidir **quais setores vender, por quais canais e quando abrir cada lote**.

> Projeto do **Bootcamp Generation Brasil – Análise de Dados** · Desafio Técnico 2 · Tema 08
> Professor orientador: Luys Chiavini

---

## 📌 Resumo para o gestor

- **A base é confiável:** 0 nulos, 0 duplicados, 0 vendas sem atração e 0 vendas registradas após o show.
- **VIP e camarote pagam a conta:** são 25,3% dos ingressos e **58,5% do faturamento**.
- **O ticket médio engana:** a média é R$ 372,11, mas a mediana é R$ 227,56. A média reflete o mix de setores, não o preço de um ingresso típico.
- **O público compra perto do show:** mediana de 17 dias, e **71,6%** compram nos últimos 30 dias, pagando o mesmo preço de quem comprou meses antes.
- **A demanda é concentrada:** 20% das atrações vendem **79,2%** dos ingressos.
- **O digital domina:** site + app trazem **74,7% do faturamento** (R$ 15,3 milhões de R$ 20,5 milhões).

---

## 🎯 Cenário de negócio

A produtora quer usar o histórico de vendas para melhorar três decisões:

1. **Mix de ingressos:** pista, pista premium, VIP e camarote.
2. **Canais de venda:** site, app, bilheteria física e revenda parceira.
3. **Calendário de lotes:** quando abrir e quando virar cada lote.

## ❓ Perguntas de negócio

| Pergunta do gestor | Por que importa | A base responde? |
|---|---|---|
| O ticket médio serve para projetar a receita de um novo festival? | Um orçamento errado compromete a viabilidade do evento | ✅ Sim |
| Qual setor sustenta a receita? | Define onde proteger a oferta antes de ampliar a capacidade | ✅ Sim |
| Com quanta antecedência o público compra? | Define o calendário de lotes e a verba de mídia | ✅ Sim |
| O preço muda conforme a antecedência? | Mostra se a estratégia de lotes está capturando valor | ⚠️ Em parte: há a data da venda, mas não o lote de cada ingresso |
| A demanda depende de poucos headliners? | Orienta o investimento em line-up | ✅ Sim |
| Qual canal fatura mais? | Orienta o investimento em canais | ✅ Sim |
| Qual canal dá mais **margem**? | Faturamento alto não significa lucro alto | ❌ Não: faltam custo e comissão por canal |
| Os setores **esgotaram**? | Mostra se há espaço para vender mais VIP e camarote | ❌ Não: falta a capacidade de cada setor |
| Em que **horário** o público compra? | Ajuda a programar campanhas | ❌ Não: a data da venda vem sem horário |

---

## 🗂️ Dados

| Arquivo | Linhas | Conteúdo |
|---|---:|---|
| `data/atracoes.csv` | 10.100 | atração, gênero musical, edição do festival, dia da apresentação, palco e horário |
| `data/ingressos_vendidos.csv` | 55.000 | venda, atração, tipo de ingresso, canal, data da venda, valor e forma de pagamento |

**Chave de ligação:** `atracao_id`. Os dados são fictícios e foram fornecidos pelo bootcamp.

---

## 🔍 Metodologia

O notebook segue uma sequência simples: **validar → calcular → interpretar**.

| Etapa | Seções do notebook | O que foi feito |
|---|---|---|
| Validar | 6. EDA e 7. Raio-X | tipos, nulos, duplicados, integridade de `atracao_id`, merge, conversão de datas e vendas após o show |
| Calcular | 8. Análise estatística | média, mediana, moda, desvio padrão, variância e amplitude do valor (geral e por setor); antecedência de compra; vendas por atração; faturamento por palco, gênero e canal; conferência com as referências do instrutor |
| Interpretar | 9 a 11 | respostas às perguntas, insights com recomendação, gráficos e conclusão executiva |

---

## 📊 Principais resultados

### Qualidade dos dados

| Verificação | Resultado |
|---|---:|
| Valores nulos | 0 |
| Linhas duplicadas / `venda_id` repetidos | 0 / 0 |
| Vendas com `atracao_id` inexistente | 0 |
| Vendas registradas após o dia do show | 0 |
| Atrações sem nenhuma venda | 1.971 (19,5%) |

### Valor do ingresso

| Segmento | Média | Mediana | Desvio padrão | % dos ingressos | % do faturamento |
|---|---:|---:|---:|---:|---:|
| **Geral** | **R$ 372,11** | **R$ 227,56** | **R$ 356,96** | 100% | 100% |
| Pista | R$ 164,92 | R$ 164,68 | R$ 49,13 | 55,2% | 24,4% |
| Pista Premium | R$ 324,82 | R$ 324,71 | R$ 72,34 | 19,6% | 17,1% |
| VIP | R$ 652,13 | R$ 655,19 | R$ 143,19 | 18,2% | 31,9% |
| Camarote | R$ 1.397,40 | R$ 1.401,01 | R$ 347,46 | 7,1% | 26,6% |

Os valores vão de R$ 80,02 a R$ 1.999,98 (amplitude de R$ 1.919,96). Dentro de cada setor, média e mediana são quase iguais: a distância entre média e mediana no geral vem da **mistura de setores**.

![Boxplot do valor por tipo de ingresso](images/boxplot_valor_por_tipo.png)

### Antecedência de compra

| Média | Mediana | Moda | Desvio padrão | Até 7 dias | Até 30 dias | Mais de 60 dias |
|---:|---:|---:|---:|---:|---:|---:|
| 24,2 dias | 17 dias | 0 (dia do show) | 24,7 dias | 27,5% | 71,6% | 8,4% |

A correlação entre antecedência e valor é **−0,0008**: o preço pago não muda com a antecedência.

![Histograma da antecedência de compra](images/histograma_antecedencia.png)

### Atrações e canais

- **Concentração:** as 2.020 atrações que mais venderam (20%) têm 79,2% dos ingressos. A mediana é de 2 ingressos por atração. Uma única atração (691) vendeu 18.136 ingressos, 33,0% da base.
- **Canais:** site 39,9% e app 34,8% do faturamento; bilheteria física 15,5%; revenda parceira 9,8%. O ticket médio quase não muda entre canais (de R$ 367,76 a R$ 383,46).

---

## 💡 Insights e recomendações

| # | Insight | Recomendação |
|---|---|---|
| 1 | 71,6% compram nos últimos 30 dias, pelo mesmo preço de quem compra meses antes | **Lotes com preço crescente:** 1º lote mais barato e limitado; viradas nos últimos 30 dias e na última semana |
| 2 | VIP + camarote = 25,3% dos ingressos e 58,5% do faturamento; 1 camarote ≈ 8,5 ingressos de pista | **Proteger a oferta de VIP e camarote** e planejar a receita **por setor**, não pelo ticket médio geral |
| 3 | Site + app = 74,7% do faturamento, com o mesmo ticket dos outros canais | **Investir no app e no site**, com aviso de virada de lote e compra rápida |
| 4 | 20% das atrações vendem 79,2% dos ingressos | **Montar o line-up a partir dos headliners** e validar os dados da atração 691 |

**Limitações:** a base não tem custo ou comissão por canal, capacidade por setor nem o lote de cada venda. Esses são os próximos dados a pedir para medir o resultado das recomendações.

---

## 📁 Estrutura do repositório

```
Festival_de_Musica/
├── data/
│   ├── atracoes.csv
│   └── ingressos_vendidos.csv
├── docs/
│   ├── Festival de Música (Entrevista).pptx
│   └── Relatorio_Executivo_Festival_Musica.docx
├── images/
│   ├── boxplot_valor_por_tipo.png
│   └── histograma_antecedencia.png
├── notebooks/
│   └── Generation_Festival_de_Musica_Tema08.ipynb
├── requirements.txt
└── README.md
```

## ▶️ Como executar

**No Google Colab (recomendado):**

1. Abra o notebook pelo botão: [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/leandroanalytics/Festival_de_Musica/blob/main/notebooks/Generation_Festival_de_Musica_Tema08.ipynb)
2. No menu **Arquivos** do Colab, faça upload de `atracoes.csv` e `ingressos_vendidos.csv` (pasta `data/`). Eles ficam em `/content/`, que é o caminho usado no notebook.
3. Clique em **Ambiente de execução → Executar tudo**.

**Localmente:** instale as bibliotecas com `pip install -r requirements.txt` e troque o caminho `/content/` por `../data/` nas duas células de importação (seção 6.1).

## 🛠️ Ferramentas

Python · pandas · NumPy · Matplotlib · Seaborn · Google Colab

---

## 👤 Autor

**Leandro Gomes** · Analista de Dados
[GitHub](https://github.com/leandroanalytics) · [LinkedIn](https://linkedin.com/in/leandroanalytics)
