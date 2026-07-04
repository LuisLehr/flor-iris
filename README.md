# 🌸 Classificação de Flores Iris com Árvore de Decisão

Projeto desenvolvido durante o **curso de Data Science da Universidade Feevale**, com o objetivo de aplicar conceitos de aprendizado de máquina supervisionado para classificar espécies de flores Iris com base em suas características morfológicas.

## 📋 Sobre o Projeto

Este projeto utiliza o clássico **dataset Iris** para treinar um modelo de classificação capaz de identificar a espécie de uma flor (*Setosa*, *Versicolor* ou *Virginica*) a partir de quatro medidas:

- Comprimento da sépala (`sepal.length`)
- Largura da sépala (`sepal.width`)
- Comprimento da pétala (`petal.length`)
- Largura da pétala (`petal.width`)

## 🧠 Técnicas Utilizadas

- **Manipulação de dados** com `pandas` e `numpy`
- **Divisão treino/teste** com `train_test_split` (70% treino / 30% teste)
- **Árvore de Decisão** (`DecisionTreeClassifier`) com critério de entropia
- **Visualização da árvore** gerada com `matplotlib`
- **Avaliação do modelo** por acurácia, matriz de confusão e relatório de classificação
- **Matriz de confusão** visualizada com `seaborn`

## 📊 Resultado

O modelo treinado alcançou uma acurácia de aproximadamente **95%** na base de teste, classificando corretamente a grande maioria das flores nas três espécies.

## 🗂️ Estrutura do Projeto

```
projeto-flor-iris/
├── flores_iris.ipynb   # Notebook com todo o desenvolvimento do modelo
└── iris.csv            # Dataset utilizado (150 registros de flores Iris)
```

## ⚙️ Como Executar

1. Clone este repositório
2. Instale as dependências:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```
3. Abra o notebook `flores_iris.ipynb` no Jupyter Notebook, Google Colab ou VS Code
4. Execute as células em ordem

## 🎓 Contexto

Projeto acadêmico desenvolvido durante o curso de **Data Science da Feevale**, com foco no aprendizado prático de um pipeline completo de machine learning: desde a leitura e preparação dos dados até o treinamento, predição e avaliação de um modelo de classificação.

## 🛠️ Tecnologias

- Python
- Pandas / NumPy
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook