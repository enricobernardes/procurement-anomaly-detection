# Anomalias em compras: a regra simples ganhou do algoritmo

Em 257 mil linhas de compras públicas reais (US$ 6,1 bilhões), revisar só **1% das linhas, pelos maiores valores, encontra 79% do dinheiro** de um erro de digitação no preço. O Isolation Forest, um algoritmo de detecção de anomalias, encontra 43%.

![Resultado](images/hero.png)

## Problema
Nenhuma equipe de suprimentos confere tudo. **Se só dá para revisar uma parte pequena das compras, quais merecem a revisão?**

## Dados
- **Fonte:** [Purchase Order Data, Estado da Califórnia (data.gov)](https://catalog.data.gov/dataset/purchase-order-data), julho de 2012 a junho de 2015. **Dados reais.** Uso a versão limpa do meu projeto [procurement-spend-analysis](https://github.com/enricobernardes/procurement-spend-analysis).
- 257.303 linhas, 9.778 fornecedores, 106 órgãos. Ficaram de fora as linhas sem categoria ou sem fornecedor.

| Coluna | Significado |
|---|---|
| data, pedido | Data e número do pedido |
| orgao_id, fornecedor_id, categoria_id | Quem comprou, de quem e o quê |
| quantidade, preco_unitario, valor | Valores da linha (US$) |

**Termos:** *Isolation Forest* isola cada compra com cortes ao acaso; a que se separa rápido é a diferente. *MAD* é um desvio calculado em torno da mediana, que não se deixa levar pelos extremos.

## Abordagem
1. **Comparar cada compra com o seu grupo:** preço, quantidade e valor contra o histórico do fornecedor, da categoria e do órgão.
2. **Criar o gabarito:** ninguém marcou os erros reais, então **simulei** 500 erros de digitação (preço ×10 e ×100) em compras reais, com 5 sorteios diferentes.
3. **Comparar seis métodos** com o mesmo esforço de revisão.
4. **Procurar repetições:** pedidos diferentes, idênticos e no mesmo dia.

## Resultados (erro simulado de ×10, média de 5 sorteios)
| Método | Dinheiro do erro achado, revisando 1% | Erros achados, revisando 5% |
|---|---|---|
| **Revisar os maiores valores** | **79%** | **32%** |
| Duas listas: maior valor + preço estranho | 71% | 29% |
| Dinheiro acima do normal do fornecedor | 65% | 32% |
| Isolation Forest (5 medidas) | 43% | 15% |
| Preço fora do padrão da categoria | 16% | 15% |
| Preço fora do padrão do fornecedor | 4% | 30% |

**Repetições:** 950 grupos de pedidos idênticos no mesmo dia, com US$ 120 milhões além do primeiro pedido. Os 50 maiores grupos somam 80% desse valor. É uma fila para conferir, não uma acusação.

## Conclusão
Comece pela regra simples e só troque se a complexa provar que é melhor. Aqui, ordenar por valor protege o dinheiro, e a lista de repetições cabe em 50 conferências. Para achar os erros pequenos, o caminho é melhorar o cadastro, não o algoritmo.

## Limitações
- Os erros são simulados e de um tipo só. Outros problemas, como preço 30% acima do mercado, exigem comparar o mesmo item.
- A base não traz unidade de medida, e por isso o preço unitário mistura caixa com unidade.
- Pedidos idênticos podem ser rotina, como entregas em locais diferentes.

## Próximos passos
- Comparar o preço do mesmo item usando a descrição do produto
- Testar com erros reais, marcados por quem revisa

## Tecnologias
Python (pandas, scikit-learn, matplotlib) · IA

## Como rodar
Abra `anomaly_detection.ipynb` no Google Colab e clique em "Executar tudo". Os dados são baixados na primeira execução.

---
*Construído com apoio de IA; a pergunta de negócio, as decisões e as conclusões são minhas.*
