#### ⭐ Featured work

| | Project | About |
|---|---|---|
|---|---|---|
| 🗳️ | [**The Changing Structure of Presidential Vote Choice**](https://github.com/kd4greene/predicting-presidential-vote-choice) | 9 model families on 12,676 ANES voters (2016–2024): **.998 AUC**, ablations, voter clustering |
| 🤖 | [**Autonomous SQL Analyst**](https://github.com/kd4greene/llm-sql-analyst-agent) | Tool-calling LLM agent over a sandboxed, read-only DuckDB that writes its own data-backed safety report · CLI, 25 tests, CI |
| 🛡️ | [**Red-Teaming an LLM Router**](https://github.com/kd4greene/llm-prompt-red-teaming) | Short vs. long prompts for an LLM classifier, and the adversarial queries that break them |
| ⚖️ | [**Auditing Fairness in Criminal Risk Scores**](https://github.com/kd4greene/compas-fairness-audit) | A COMPAS recidivism model tested against competing fairness definitions |
| 📰 | [**Context Over Keywords**](https://github.com/kd4greene/context-over-keywords-news-classifier) | BiLSTM vs. CNN-BiLSTM vs. DistilBERT on 134K news articles (**0.784 test macro F1**) |

📄 **Policy writing:** [*The Open Algorithm Act*](writing/open_algorithm_act_policy_proposal.pdf), a 54-page federal proposal for audits, researcher access, and transparency for social-media recommendation algorithms

#### 🗣️ LLMs, NLP & transformers
- [**Fine-Tuning BERT vs. DistilBERT**](https://github.com/kd4greene/bert-vs-distilbert-sentiment): accuracy vs. compute across context length, data size, and model size (**90.8%**)
- [**IMDB Sentiment with GloVe**](https://github.com/kd4greene/glove-imdb-sentiment): frozen vs. fine-tuned embeddings, from 79.6% to **88.3%**
- [**BERT Embeddings for Spam & Search**](https://github.com/kd4greene/bert-embedding-spam-detector): 768-d transformer embeddings for classification and semantic search
- [**Semantic Paragraph Search (SQuAD)**](https://github.com/kd4greene/squad-semantic-search): the retrieval layer of a QA / RAG system, built from first principles
- [**Writing Like Jane Austen**](https://github.com/kd4greene/austen-ngram-language-model): an n-gram language model with temperature, perplexity, and beam search
- [**From-Scratch Naive Bayes Spam Filter**](https://github.com/kd4greene/naive-bayes-spam-from-scratch): hand-built tokenizer, log-space classifier, and ROC analysis

#### 🧠 Deep learning & computer vision
- [**How Much to Unfreeze?**](https://github.com/kd4greene/mobilenetv2-transfer-learning): four MobileNetV2 fine-tuning strategies for scene recognition (**92.6%**)
- [**Scene Recognition with CNNs from Scratch**](https://github.com/kd4greene/cnn-scene-classifier-from-scratch): batch norm, global average pooling, and VGG on 1K images
- [**Regularizing Deep Networks**](https://github.com/kd4greene/deep-net-regularization-lab): activations, dropout, and L2, and why stacking them all backfired
- [**Forest Cover Type Classification**](https://github.com/kd4greene/forest-cover-hyperparameter-tuning): batch size, learning rate, and a cosine-decay schedule worth +16 points
- [**Sizing Neural Networks for Breast-Cancer Diagnosis**](https://github.com/kd4greene/breast-cancer-nn-architecture-study): five architectures, class weighting, and overfitting diagnosis
- [**Conscientious Cars**](https://github.com/kd4greene/conscientious-cars-dog-detection): KNN vs. MLP vs. CNN for spotting dogs in a self-driving car's camera feed (**96.3%**)
- [**Expression-Triggered AR Face Filter**](https://github.com/kd4greene/expression-triggered-face-filter): real-time MediaPipe face mesh that reacts to your expressions

#### 🎯 Reinforcement learning & decision-making
- [**Teaching a Rover to Navigate with Q-Learning**](https://github.com/kd4greene/q-learning-rover): ε-greedy exploration and a policy learned over 1,710 states
- [**LinUCB Recipe Recommender**](https://github.com/kd4greene/linucb-recipe-recommender): a contextual-bandit recommender that learns your taste online
- [**Choosing the Right Bandit**](https://github.com/kd4greene/bandit-algorithm-selection): data-driven algorithm choice, with regret of 5 vs. 691 for random
- [**Speed vs. Comfort: MDP Treatment Planning**](https://github.com/kd4greene/mdp-treatment-planner): how reward design changes the optimal policy
- [**Drone Controller Forensics**](https://github.com/kd4greene/lqr-drone-controller-forensics): debugging an LQR quadcopter from its flight logs
- [**Game Trees, Nim & Mazes**](https://github.com/kd4greene/minimax-nim-maze-solver): minimax, adversarial search, and dynamic programming

#### ⚖️ Causal inference & responsible AI
- [**Finding Causal Effects Without an Experiment**](https://github.com/kd4greene/matching-iv-rdd-causal-effects): matching, bootstrap, instrumental variables, and regression discontinuity
- [**Confounders, Colliders & False Discoveries**](https://github.com/kd4greene/dags-ipw-and-multiple-testing): causal DAGs, IPW, Mahalanobis matching, and the multiple-testing trap
- [**When Standard Errors Lie**](https://github.com/kd4greene/robust-inference-and-diff-in-diff): robust SEs, event studies, and difference-in-differences under broken assumptions
- [**Who Votes, Who Governs, What We Pay**](https://github.com/kd4greene/public-data-democracy-government-media): public data on voter turnout, government workforce diversity, and streaming prices

#### 📈 Forecasting & time series
- [**Forecasting New York Electricity Demand**](https://github.com/kd4greene/lstm-electricity-demand-forecasting): LSTM architectures and direct vs. autoregressive 24-hour forecasts
- [**Monte Carlo Portfolio Risk Engine**](https://github.com/kd4greene/monte-carlo-portfolio-risk): efficient frontier plus simulation-based confidence in the "best" asset
- [**Buy Low, Freeze, Sell High**](https://github.com/kd4greene/seasonal-price-arbitrage-forecaster): seasonal forecasting, backtesting, and profit-under-uncertainty analysis

#### 🏠 Predictive modeling & analytics
- [**From One Tree to 675**](https://github.com/kd4greene/ames-tree-ensembles): decision trees vs. gradient boosting, cutting home-price error by **35%**
- [**Ames Housing Price Pipeline**](https://github.com/kd4greene/ames-housing-price-pipeline): imputation, cross-validation design, and stepwise selection vs. ridge
- [**Income Prediction on U.S. Census Data**](https://github.com/kd4greene/adult-income-gradient-boosting): imbalanced classification with gradient boosting (**0.848 balanced accuracy**)
- [**Regression from First Principles**](https://github.com/kd4greene/regression-from-first-principles): OLS, bias–variance, and polynomial model selection
- [**Zillow Home Valuation Pipeline**](https://github.com/kd4greene/zillow-home-valuation) *(team project)*: leak-free cleaning and model selection on 77K listings
- [**Chemistry → Quality**](https://github.com/kd4greene/chemistry-to-quality-prediction): predicting expert ratings from lab measurements with PCA and cross-validation
- [**Grounded: How Weather Drives U.S. Flight Delays**](https://github.com/kd4greene/flight-delays-and-weather): heavy snow raises the delay rate from 16% to **40%**
- [**Google Ads Campaign Analytics**](https://github.com/kd4greene/google-ads-campaign-analytics): cleaning 2,600 messy ad records and testing what drives sales
- [**Ford Safety Incident Explorer**](https://github.com/kd4greene/ford-nhtsa-safety-dashboard): a Power BI dashboard over 139K NHTSA incident records
