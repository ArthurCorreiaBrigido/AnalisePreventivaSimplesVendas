# Análise Preventiva Simples de Vendas

## Descrição
Este projeto apresenta uma análise preditiva aplicada a um conjunto de dados fictícios de Vendas e visa prever o faturamento ao longo do tempo por meio de uma série temporal simplificada. 

## Pontos Importantes 
- Base limitada com apenas 57 registros (pequena e simples)
- Dificuldade na elaboração de modelos mais sofisticados
- Risco de overfitting
- Mais recomendado utilizar regressão linear
- Em caso de regressão polinomial utilizar no máximo grau 2
- Validação Cruzada utilizando K-Fold com K pequeno é mais recomendado

## Etapas
1. Entendimento do problema
2. Limpeza dos dados
3. Engenharia de features
4. Modelagem
5. Avaliação
6. Conclusão

## Interpretação dos resultados obtidos
- Modelo Linear
  - MAE = 2716
  - RMSE = 3981

- Modelo Polinomial
  - MAE = 12717406
  - RMSE = 3566

- Validação Cruzada
  - Linear: RMSE = 5695
  - Polinomial: RMSE = 4802

 ## Conclusão
- O modelo polinomial apresentou melhor desempenho, porém a diferença deve ser analisada com cautela devido ao tamanho reduzido da amostra.
- Existe uma leve não-linearidade nas vendas
- O crescimento/queda são inconstantes
