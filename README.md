# Anatomia dos Vendedores: Despacho, Trânsito e Avaliação na Olist

Análise exploratória e diagnóstica sobre como falhas de despacho do vendedor e atrasos de trânsito logístico se relacionam com o volume de entregas atrasadas e as notas de avaliação (`review_score`) no e-commerce brasileiro.

---

## Objetivo

Separar os atrasos na entrega final em duas origens operacionais — **atraso no despacho do vendedor** (`shipping_limit_date` vs. `order_delivered_carrier_date`) e **atraso no trânsito** após a postagem — para identificar onde se concentram os gargalos e como cada cenário afeta a satisfação do cliente.

---

## Fonte de Dados

Base pública **Brazilian E-Commerce Public Dataset by Olist** (Kaggle):

* `olist_orders_dataset.csv`: status do pedido e marcos temporais de aprovação, postagem, entrega e estimativa.
* `olist_order_items_dataset.csv`: itens por pedido, `seller_id` e `shipping_limit_date`.
* `olist_sellers_dataset.csv`: identificação, cidade e estado (`seller_state`) dos vendedores.
* `olist_order_reviews_dataset.csv`: notas de avaliação (`review_score`, de 1 a 5).

---

## Metodologia e Engenharia de Features

1. **Filtro e consolidação:** Seleção de pedidos entregues (`order_status == 'delivered'`) e agregação de `review_score` por `order_id` antes da junção com itens e vendedores.
2. **Métricas de tempo (em dias):**
   * `dispatch_delay_days`: `order_delivered_carrier_date - shipping_limit_date` (`late_dispatch = dispatch_delay_days > 0`).
   * `transit_days`: `order_delivered_customer_date - order_delivered_carrier_date`.
   * `delivery_delay_days`: `order_delivered_customer_date - order_estimated_delivery_date` (`late_delivery = delivery_delay_days > 0`).
3. **Filtro de volume mínimo:** Avaliação de vendedores com corte mínimo de itens (ex.: `>= 50` itens) para reduzir distorção por amostras pequenas.
4. **Classificação da causa raiz nos itens atrasados:**
   * `Atraso apenas no trânsito (despacho no prazo)`: entrega atrasada com postagem dentro do `shipping_limit_date`.
   * `Despacho atrasado`: postagem à transportadora após o `shipping_limit_date`.

---

## Principais Achados (Itens Entregues com Atraso)

| Origem do Atraso | Itens Atrasados | Participação (%) | Nota Média (1–5) | Atraso Médio (dias) |
| :--- | :---: | :---: | :---: | :---: |
| Atraso apenas no trânsito (despacho no prazo) | 6.240 | 71,6% | 2,55 | 9,6 dias |
| Despacho atrasado | 2.474 | 28,4% | 2,48 | 9,0 dias |

* **Volume:** 71,6% dos itens atrasados tiveram despacho no prazo, indicando peso relevante da etapa de trânsito/transporte, enquanto 28,4% já apresentaram atraso na saída do vendedor.
* **Impacto na avaliação:** Ambos os cenários reduzem drasticamente a nota média (para ~2,48–2,55) em comparação à referência de pedidos entregues no prazo (4,28).

---

## Stack e Estrutura do Repositório

* **Linguagem e bibliotecas:** Python, `pandas`, `numpy`, `matplotlib`, `seaborn`.
* **Estrutura sugerida:**
  * `notebooks/` ou `scripts/`: pipeline de limpeza, feature engineering, agregações e geração de gráficos.
  * `outputs/` ou `images/`: visualizações exportadas (dispersão/quadrantes de vendedores e painel comparativo por origem do atraso).
  * `README.md`: documentação técnica e síntese dos resultados.
