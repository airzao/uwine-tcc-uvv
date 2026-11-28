# UWine | Parte 2: Aprendizado de Máquina (AOP2)

Segunda parte do TCC em Ciência de Dados da Universidade Vila Velha (UVV), sobre a UVVine, um clube de vinhos fictício com mais de 1 milhão de notas fiscais. A Parte 1, que definiu o tamanho ideal da amostra, está na [raiz deste repositório](../).

## O problema

Com conjuntos do tamanho ideal definido na Parte 1, a UVVine quer responder três perguntas sobre os seus clientes:

1. Quanto cada cliente gasta por nota fiscal? (regressão)
2. Que grupos naturais de clientes existem? (clusterização)
3. Qual é o tipo de conta do cliente: ESSENTIAL, VIP ou PRIME? (classificação)

## Objetivos

- Treinar e comparar algoritmos e escolher o melhor modelo para cada pergunta.
- Medir o desempenho em train, validation e test, com intervalos de confiança por validação cruzada e bootstrap.
- Testar cada modelo numa amostra aleatória da população (sample).
- Juntar os três resultados num relatório para a gestão.

## Tecnologias

Python, Pandas, NumPy, SciPy, Scikit-learn, Matplotlib, Seaborn e Google Colab (Jupyter Notebook).

## Arquivos desta pasta

| Arquivo | Conteúdo |
| --- | --- |
| `ARIDALTON_JUNIOR_2.ipynb` | notebook da Parte 2, executado |
| `AOP2.pdf` | notebook convertido em PDF (entrega da AOP2) |
| `train.csv` | conjunto de treinamento, 5.400 notas |
| `validation.csv` | conjunto de validação, 5.400 notas |
| `test.csv` | conjunto de teste, 5.400 notas |
| `sample.csv` | amostra aleatória da população, 5.400 notas |

## Os conjuntos

- **Tamanho:** cada conjunto tem o tamanho ideal da Parte 1, 5.400 notas, num total de 16.200. Todos foram sorteados da base sem outliers (1.107.007 notas).
- **Proporção:** cada um segue a proporção real das contas: 63,9% ESSENTIAL, 21,0% VIP e 15,0% PRIME. Usei a proporção real, e não a alocação de Neyman, para que os modelos aprendam com o cliente típico da UVVine.
- **Equivalência:** não há nenhuma nota repetida entre os conjuntos. O Kruskal-Wallis do gasto (p-valor de 54,91%) e o qui-quadrado das contas (p-valor de 85,85%) confirmam que eles são equivalentes.

## Etapas

Cada modelo passa pelo mesmo ciclo:

1. **Normalizar, mapear e discretizar:**
   - a opinião do cliente vira 5 níveis de satisfação;
   - região, sexo e estado civil viram colunas 0/1 (one-hot);
   - os valores negativos das médias do vinho são corrigidos;
   - a normalização é ajustada só no train.
2. **Separar entrada (X) e saída (y), sem vazamento de informação:** nenhum modelo usa a resposta de outro como entrada.
3. **Comparar algoritmos** e escolher o melhor pela validação.
4. **Calcular intervalos de confiança:** validação cruzada no train e bootstrap de 1.000 repetições.
5. **Medir e plotar** as métricas em train, validation e test.
6. **Testar na sample**, a amostra aleatória da população.

## Resultados

| Modelo | Algoritmo escolhido | Train | Validation | Test | Sample |
| --- | --- | --- | --- | --- | --- |
| Regressão do gasto | Ridge (entre 6) | R² 0,759 | R² 0,744 | R² 0,753 | R² 0,756 |
| Clusterização | KMeans, k = 3 | silhueta 0,929 | silhueta 0,934 | silhueta 0,931 | silhueta 0,932 |
| Classificação da conta | Linear SVM (entre 10) | acurácia 98,1% | acurácia 98,4% | acurácia 98,2% | acurácia 97,9% |

### Regressão do gasto por nota

- **Modelo:** o Ridge foi escolhido entre Regressão Linear, Ridge, KNN, Árvore de Decisão, Random Forest e Gradient Boosting. O R² de validação ficou em 0,7441, com IC 95% de 0,7272 a 0,7616, e o erro médio em cerca de 255 reais por nota.
- **Variáveis:** a renda é a única que pesa. Cada nota vale em média 11% da renda bruta, numa faixa de 4% a 18% que varia ao acaso, e por isso o R² tem teto perto de 0,75.
- **Total:** o total da sample, 4.006.686,82 reais, foi estimado com erro de 0,78%.

### Clusterização dos clientes

- **Modelo:** KMeans com k = 3, escolhido pelo cotovelo e pela silhueta. A entrada é só a renda: o gasto e a conta ficaram de fora porque são as respostas dos outros modelos. O ARI de 1,00 mostra que o modelo é estável.
- **Grupos:** os três grupos coincidem com as contas em 98% dos clientes, com fronteiras de renda em cerca de 5.035 e 12.778 reais.
- **Satisfação:** é igual nos três grupos, entre 3,7 e 3,8 numa escala de 1 a 5.

### Classificação do tipo de conta

- **Modelo:** o Linear SVM teve o maior score entre Nearest Neighbors, Linear SVM, RBF SVM, Gaussian Process, Decision Tree, Random Forest, Neural Net, AdaBoost, Naive Bayes e QDA. A acurácia de validação ficou em 98,37%, com IC 95% de 98,04% a 98,70%.
- **Acerto por conta no test:** 99,6% dos ESSENTIAL, 96,7% dos VIP e 94,5% dos PRIME.
- **Erros:** 95,8% dos erros no test são clientes com renda típica de outra conta.

## Conclusões para a gestão

- **A renda explica o cliente.** Ela define o gasto, o grupo e a conta. Opinião, região, sexo, estado civil e vinho preferido praticamente não pesam.
- **Regra das contas:** até cerca de 5 mil reais de renda, ESSENTIAL; de 5 mil a 12,8 mil, VIP; acima disso, PRIME.
- **Cerca de 2% dos clientes estão fora da faixa da própria conta:** 0,7% têm renda de uma conta superior (candidatos a subir de conta) e 1,2% têm renda abaixo da própria conta.
- **Uso do regressor:** ele serve para projetar o faturamento total, e não a compra de um cliente específico. Para melhorar a regressão, seria preciso coletar o histórico de compras e os vinhos comprados em cada nota.

## Como rodar

1. Abra o `ARIDALTON_JUNIOR_2.ipynb` no Google Colab.
2. Envie os quatro CSVs desta pasta para os arquivos da sessão.
3. Use **Ambiente de execução > Executar tudo**. Leva alguns minutos.

## Vídeo

- Parte 2: LINK_DO_VIDEO_DA_PARTE_2

## Autor

Aridalton de Sousa Moreira Júnior. Ciência de Dados, Universidade Vila Velha (UVV), 2026.
