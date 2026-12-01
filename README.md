Este projeto trabalha com detecção de fraudes em cartão de crédito 💳.

99,83% são transações normais e 0,17% são transações fraudulentas.

O problema é que um modelo poderia classificar praticamente tudo como normal e ainda conseguir uma acurácia de aproximadamente 99,83%.

Primeira parte do notebook: Preparação do dados

Carregou a base de transações.

Criou a coluna Amount_log, aplicando transformação logarítmica ao valor das transações.

Separou os dados em treino e teste, mantendo a proporção das classes com stratify=y.

Aplicou StandardScaler à coluna Amount, ajustando o scaler somente com os dados de treino.

Aplicou undersampling somente nos dados de treino, deixando a quantidade de transações normais igual à quantidade de fraudes.

Segunda Parte: Comparar modelos

Com Regressão logística + Undersampling: 
- Precisão: 0,03
- Recall: 0,90
- F1-Score: 0,05
  
Com Random Forest:
- Precisão: 0,97
- Recall: 0,71
- F1-Score: 0,81

O que isso significa?
- Regressão Logística: identificou aproximadamente 90% das fraudes, mas gerou muitos falsos positivos. Sua precisão foi de apenas 3%.
- Random Forest: apresentou precisão de 97%, ou seja, quando classificou uma transação como fraude, quase sempre acertou. Entretanto, identificou aproximadamente 71% das fraudes.

Na Regressão Logística o modelo classificou uma transação como fraude quando sua probabilidade estimada de fraude era igual ou superior a 30%. Desta forma, o modelo foi mais rigoroso,
o que aumentou o recall, ou seja, o modelo classificou mais fraudes. Porém, aumentou a quantidade de transações normais clssificadas como fraudes.

Terceira parte: O SHAP

O SHAP foi aplicado ao Random Forest. A ideia é ajudar a entender como as variáveis contribuem para as previsões do modelo.
