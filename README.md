# DataDrive - Otimização de Engajamento através de Ciência de Dados

## Contexto e Problema do negócio

Nosso sistema de fidelidade (pontos) é um ativo valioso, mas seus dados estão subutilizados. Sabemos que os usuários interagem, mas não compreendemos porque ou como prever e influenciar seu comportamento.

**O desafio central é:** Como transformar dados brutos de interação em insights acionáveis e produtos automatizados que aumentem significativamente o engajamento e a retenção de usuários?

Este projeto não é apenas sobre criar um modelo; é sobre construir a capacidade interna de usar dados para guiar decisões de produto e marketing.

## Objetivos e Metas (OKRs)
Para sair do vago e ir para o mensurável, definimos:

**Objetivo Princial:** Aumentar o engajamento sustentável dos usuários no programa de pontos.

- **KR 1 (Key Result):** Aumentar a taxa de retenção dos usuários (D+30) em 15% nos próximos 6 meses.
* **KR 2:** Aumentar a frequência média de resgate de pontos por usuário ativo em 20%.
+ **KR 3:** Identificar e re-engajar 500 usuários "dormentes" (inativos por >60 dias).

## Abordagem e Metodologia
### Fase 1: Definição do Problema de Negócio & CRISP-DM
- **Desafio Prático:** Realizar uma reunião de escuta com (ou criar personas para) os stakeholders de Marketing e Produto. Entender suas dores e traduzir o objetivo de "aumentar o engajamento" em um problema de Machine Learning mensurável.

* **Entregável:** Um documento (no README ou em /docs) definindo:

  **1. Objetivo de Negócio:** Aumentar a retenção (D+30) em X%.

  **2. Objetivo de Data Science:** Classificar usuários com alta propensão a resgatar nos próximos 7 dias.

  **3. Critérios de Sucesso:** O modelo precisa ter pelo menos Y% de precisão (Precision) para ser economicamente viável (não queremos disparar promoções para quem não vai resgatar).

  **4. Como usamos o CRISP-DM:** Esta fase cobre os primeiros passos do framework (Business Understanding e Data Understanding).

### Fase 2: Conhecendo o Banco de Dados
- **Desafio Prático:** Virar um detetive de dados. Explorar todas as tabelas (users, transactions, points_balance, redemptions, etc.) e gerar um Dicionário de Dados.

* **Entregável:**
    1. Um mapa mental ou diagrama de relacionamento entre as tabelas.
     
    2. Um notebook com:
      - Queries SQL ou código Python para explorar as tabelas.
      * Estatísticas descritivas para cada variável potencial.
      + Identificação de dados missing, outliers e relações iniciais.

### Fase 3: Feature Store & Safras
- **Desafio Prático:** Não vamos só criar features soltas. Vamos pensar como engenheiros de ML e construir uma Feature Store modular e reutilizável.

* **Entregável:**

  **1. Definição de Contextos:** Criar features agrupadas por contexto (ex.: features_de_comportamento.py, features_de_valor.py, features_temporais.py).
  
  **2. Criação das Safras (Janelas Temporais):** Definir o ponto de corte (a data "de hoje" da análise) e criar várias safras de dados (ex.: a cada semana) para testar a robustez do modelo ao longo do tempo.
  
  **3. Código Modular:** Scripts Python na pasta /src/features que, ao serem executados, criam e armazenam as features de forma consistente.

### Fase 4: Definição da Variável Resposta & ABT
- **Desafio Prático:** Este é o coração do projeto. A pergunta é: "Como definir, com código, se um usuário 'resgatou' em uma janela de tempo futura?".

* **Entregável:**

  **1. Lógica de Labeling:** Código que, para cada usuário em cada "safra", verifica se ele resgatou pontos nos próximos N dias (ex.: 7 dias). Isso gera a variável resposta resgatou_proximos_7d (1 para sim, 0 para não).

  **2. Analytics Base Table (ABT):** Uma tabela única, onde cada linha é um usuário em um ponto no tempo, com todas as features (explicativas) e a variável resposta (o que queremos prever). Esta é a tabela final para treinar o modelo.

### Fase 5: Treinar Algoritmos & SEMMA
- **Desafio Prático:** Aqui entramos no SEMMA (Sample, Explore, Modify, Model, Assess). O desafio é ir além do RandomForest padrão.

* **Entregável:**

  **1. Notebook de Modelagem:** Implementando o SEMMA.

  **2. Sample & Explore:** Criar amostras de treino/validação/teste. Analisar a correlação das features.

  **3. Modify:** Aplicar técnicas para lidar com classes desbalanceadas (já que poucos usuários resgatam em uma janela de 7 dias), como SMOTE ou class weights.

  **4. Model & Assess:** Treinar e comparar pelo menos 3 algoritmos (ex.: Logistic Regression, XGBoost, LightGBM). Avaliar com métricas de negócio (Curva Lift, Precision@TopK) além da simples acurácia.

  **5. Tuning de Hiperparâmetros:** Usar Optuna ou Hyperopt para encontrar a melhor versão do modelo campeão automaticamente.

### Fase 6: Deploy no Bot & MLFlow
- **Desafio Prático:** O momento da verdade. O modelo não pode ficar num notebook. Ele precisa ser usado pelo Bot em tempo real.

* **Entregável:**

  **1. Empacotamento com MLFlow:** Salvar o modelo, suas dependências e metadados no MLFlow Model Registry. Isso garante que podemos versionar e promover modelos de forma confiável.

  **2. API de Predição:** Criar uma API REST em FastAPI que recebe um user_id e retorna a probabilidade de resgate e uma recomendação de ação.

  **3. Integração com o Bot:** Modificar a lógica do Bot para, em momentos estratégicos (ex.: usuário visualiza catálogo), consultar a API e personalizar a mensagem basedo no score ("Ei, vejo que você tem muitos pontos! Que tal este produto popular?").

### Fase 7: Orquestração com Mage (Tópico Adicional)
- **Desafio Prático:** Tornar todo o processo repetível e automatizado. A Mage vai orquestrar a "mágica" do início ao fim.

* **Entregável:**

  **1. Pipeline de Treinamento:** Um pipeline na Mage que, quando executado:

  - Puxa os dados mais recentes.
  * Gera novas features.
  + Constrói a nova ABT.
  - Treina o modelo e avalia seu desempenho.
  * Se for melhor que o modelo em produção, promove-o automaticamente no MLFlow.

  **2. Pipeline de Inferência:** Um pipeline que gera scores (previsões) para todos os usuários ativos diariamente e os carrega em um banco de dados para que o Bot consulte rapidamente.


