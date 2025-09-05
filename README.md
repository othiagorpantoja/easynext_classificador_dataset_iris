# Classificador de Espécies de Flores - Dataset Iris

## 📋 Descrição do Projeto

Este projeto implementa um sistema de classificação de espécies de flores usando o dataset Iris, demonstrando conceitos fundamentais de **Aprendizado Supervisionado** em Machine Learning.

## 🎯 Objetivos

- Implementar um classificador de espécies de flores usando o dataset Iris
- Demonstrar conceitos de aprendizado supervisionado
- Comparar diferentes algoritmos de classificação
- Analisar a evolução da IA e suas aplicações no dia a dia

## 📊 Dataset Iris

O dataset Iris contém informações sobre três espécies de flores:
- **Setosa** (50 amostras)
- **Versicolor** (50 amostras) 
- **Virginica** (50 amostras)

Cada amostra possui 4 características:
- Comprimento da sépala (cm)
- Largura da sépala (cm)
- Comprimento da pétala (cm)
- Largura da pétala (cm)

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **Scikit-learn** - Biblioteca de Machine Learning
- **Pandas** - Manipulação de dados
- **Matplotlib/Seaborn** - Visualização de dados
- **NumPy** - Computação numérica
- **Jupyter Notebook** - Ambiente de desenvolvimento

## 🚀 Como Executar

### Opção 1: Google Colab (Recomendado)
1. Abra o arquivo `classificador_iris.ipynb` no Google Colab
2. Execute todas as células sequencialmente
3. As bibliotecas necessárias serão importadas automaticamente

### Opção 2: Ambiente Local
1. Clone o repositório:
```bash
git clone <url-do-repositorio>
cd easynext_classificador_dataset_iris
```

2. Instale as dependências:
```bash
pip install -r requirements.txt
```

3. Execute o notebook:
```bash
jupyter notebook classificador_iris.ipynb
```

## 📁 Estrutura do Projeto

```
easynext_classificador_dataset_iris/
├── classificador_iris.ipynb    # Notebook principal
├── README.md                   # Este arquivo
└── requirements.txt            # Dependências (se necessário)
```

## 🔬 Metodologia

### 1. Carregamento e Exploração dos Dados
- Carregamento do dataset Iris via scikit-learn
- Análise exploratória com estatísticas descritivas
- Visualizações para entender a distribuição dos dados

### 2. Pré-processamento
- Separação de atributos (X) e rótulos (y)
- Divisão em conjuntos de treino (80%) e teste (20%)
- Verificação da distribuição das classes

### 3. Treinamento dos Modelos
- **Árvore de Decisão**: Algoritmo baseado em regras de decisão
- **K-Nearest Neighbors (KNN)**: Classificação baseada em vizinhos próximos

### 4. Avaliação do Desempenho
- Cálculo de acurácia
- Relatórios de classificação (precisão, recall, F1-score)
- Matrizes de confusão
- Validação cruzada (5 folds)

### 5. Teste com Novos Exemplos
- Criação de exemplos fictícios
- Classificação de novas flores
- Visualização dos resultados

## 📈 Resultados Esperados

Os modelos devem alcançar alta acurácia (>95%) no dataset Iris, que é um problema de classificação relativamente simples e bem separável.

## 🧠 Conceitos de IA Abordados

### Aprendizado Supervisionado
- Treinamento com dados rotulados
- Aprendizado de padrões para fazer previsões
- Avaliação com dados não vistos

### Algoritmos de Classificação
- **Árvore de Decisão**: Cria regras hierárquicas de decisão
- **KNN**: Classifica baseado na similaridade com exemplos conhecidos

### Métricas de Avaliação
- **Acurácia**: Proporção de previsões corretas
- **Precisão**: Proporção de previsões positivas corretas
- **Recall**: Proporção de casos positivos identificados
- **F1-Score**: Média harmônica entre precisão e recall

## 🌟 Aplicações Práticas

O conhecimento adquirido pode ser aplicado em:
- **Medicina**: Diagnóstico de doenças
- **Finanças**: Detecção de fraudes
- **Marketing**: Segmentação de clientes
- **Agricultura**: Classificação de culturas
- **Biologia**: Identificação de espécies

## 🔮 Próximos Passos

1. **Experimentar outros algoritmos**: SVM, Random Forest, Naive Bayes
2. **Otimização de hiperparâmetros**: Grid Search, Random Search
3. **Feature Engineering**: Criar novas características derivadas
4. **Datasets mais complexos**: MNIST, CIFAR-10, datasets de texto
5. **Deep Learning**: Implementar redes neurais com TensorFlow/PyTorch

## 📚 Referências

- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Iris Dataset](https://archive.ics.uci.edu/ml/datasets/iris)
- [Machine Learning with Python](https://www.coursera.org/learn/machine-learning-with-python)

## 👥 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para:
- Reportar bugs
- Sugerir melhorias
- Adicionar novos algoritmos
- Melhorar a documentação

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

---

**Desenvolvido como parte do curso de Machine Learning e Inteligência Artificial**
