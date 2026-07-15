# 🚗 Sistema Inteligente de Previsão de Preços de Veículos Usados

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge\&logo=python)
![Flask](https://img.shields.io/badge/Flask-Backend-black?style=for-the-badge\&logo=flask)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?style=for-the-badge\&logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge\&logo=pandas)
![Render](https://img.shields.io/badge/Render-Deploy-46E3B7?style=for-the-badge\&logo=render)
![Lovable](https://img.shields.io/badge/Lovable-Frontend-purple?style=for-the-badge)

> **Projeto Final do curso Fundamentos de Inteligência Artificial para Análise de Dados**

---

# 🌐 Acesse a Aplicação

## 💻 Frontend

**Sistema Online**

👉 https://vehicle-value-guide.lovable.app/

---

## 🚀 API REST

**API Hospedada**

👉 https://projeto-final-dados-senai.onrender.com/

---

# 📖 Sobre o Projeto

Este projeto foi desenvolvido como requisito para conclusão do curso **Fundamentos de Inteligência Artificial para Análise de Dados**, integrando conhecimentos de Ciência de Dados, Machine Learning, Desenvolvimento Backend e Frontend em uma única aplicação.

A solução consiste em um sistema capaz de **estimar automaticamente o preço de um veículo usado** utilizando um modelo de **Machine Learning** treinado a partir de um conjunto de dados contendo informações reais sobre automóveis.

O usuário informa as características do veículo por meio de uma interface web, desenvolvida na plataforma **Lovable**, e essas informações são enviadas para uma **API REST** construída com **Flask**. A API processa os dados utilizando um modelo de **Regressão Linear** treinado com **Scikit-Learn**, retornando uma estimativa do valor do veículo em formato JSON.

Todo o backend foi disponibilizado em ambiente de produção utilizando a plataforma **Render**, permitindo que o sistema funcione integralmente pela internet.

---

# 🎯 Objetivos

* Desenvolver uma aplicação Full Stack.
* Aplicar conceitos de Inteligência Artificial.
* Construir um modelo de Machine Learning para regressão.
* Criar uma API REST para disponibilizar o modelo treinado.
* Integrar frontend e backend.
* Manipular dados utilizando Pandas.
* Realizar deploy da aplicação em nuvem.
* Aplicar boas práticas de desenvolvimento de software.

---

# 🧠 Inteligência Artificial e Machine Learning

O núcleo do projeto é um modelo de **Machine Learning Supervisionado**, desenvolvido utilizando o algoritmo **Linear Regression**, disponível na biblioteca **Scikit-Learn**.

Como o objetivo é prever um valor numérico (preço do veículo), o problema é classificado como uma tarefa de **Regressão**.

## Fluxo do treinamento

1. Leitura da base de dados
2. Tratamento dos dados
3. Separação das variáveis independentes (Features)
4. Definição da variável alvo (Target)
5. Treinamento do modelo
6. Utilização do modelo para realizar previsões

---

# 📊 Dataset

O modelo é treinado utilizando o arquivo:

```text
dataset_carros_usados_2.csv
```

## Variáveis utilizadas

| Variável      | Descrição                         |
| ------------- | --------------------------------- |
| ano           | Ano de fabricação do veículo      |
| quilometragem | Quilometragem atual               |
| motor         | Motorização do veículo            |
| num_revisoes  | Quantidade de revisões realizadas |

### Variável alvo

```text
preco
```

---

# 🏗 Arquitetura da Solução

```text
                  Usuário
                     │
                     ▼
        Frontend (Lovable)
                     │
           Requisição HTTP
                     │
                     ▼
        API REST (Python + Flask)
                     │
                     ▼
      Modelo de Machine Learning
 (Scikit-Learn - Linear Regression)
                     │
                     ▼
         Previsão do preço
                     │
                     ▼
          Resposta em JSON
                     │
                     ▼
             Interface Web
```

---

# ⚙️ Tecnologias Utilizadas

## Linguagem

* Python

## Backend

* Flask
* Flask-CORS

## Inteligência Artificial

* Scikit-Learn

## Ciência de Dados

* Pandas

## Frontend

* Lovable

## Testes

* Thunder Client
* Postman

## Deploy

* Render

---

# 📚 Bibliotecas Utilizadas

```python
from flask import Flask
from flask import jsonify
from flask import request
from flask_cors import CORS

import pandas as pd

from sklearn.linear_model import LinearRegression
```

---

# 📂 Estrutura do Projeto

```text
📁 Projeto
│
├── app.py
├── dataset_carros_usados_2.csv
├── requirements.txt
└── README.md
```

---

# 🔄 Funcionamento da Aplicação

### 1. Carregamento da Base

O sistema realiza a leitura do dataset utilizando a biblioteca **Pandas**.

```python
df = pd.read_csv("dataset_carros_usados_2.csv")
```

---

### 2. Treinamento

É criado um modelo de Regressão Linear.

```python
modelo = LinearRegression()
modelo.fit(X, y)
```

O modelo aprende a relação entre:

* Ano
* Quilometragem
* Motor
* Número de revisões

e o preço dos veículos.

---

### 3. Inicialização da API

O backend é iniciado utilizando Flask.

```python
app = Flask(__name__)
CORS(app)
```

---

### 4. Recebimento da Requisição

A API recebe os dados enviados pelo frontend em formato JSON.

---

### 5. Predição

O modelo calcula automaticamente uma estimativa do valor do veículo.

---

### 6. Resposta

A API retorna um JSON contendo o preço previsto.

---

# 🌐 Endpoints

## Verificação da API

### GET /

Retorna o status da aplicação.

Resposta:

```json
{
  "Status":"API online e funcionando!",
  "Desenvolvido por":"Luis Barbudo"
}
```

---

## Previsão de Preço

### POST /prever

### Corpo da requisição

```json
{
    "ano":2022,
    "quilometragem":35000,
    "motor":2.0,
    "num_revisoes":5
}
```

### Resposta

```json
{
    "preço":84520.77
}
```

---

# 🔄 Fluxo Completo da Aplicação

```text
Usuário

↓

Preenche os dados do veículo

↓

Frontend (Lovable)

↓

Requisição POST

↓

API Flask

↓

Modelo de Machine Learning

↓

Predição

↓

Resposta JSON

↓

Frontend

↓

Exibição do preço estimado
```

---

# 🧪 Testes

Durante o desenvolvimento foram utilizadas ferramentas para validação da API:

* Thunder Client
* Postman

Essas ferramentas permitiram validar:

* Requisições GET
* Requisições POST
* Estrutura JSON
* Integração entre frontend e backend
* Tratamento de erros
* Funcionamento da API em ambiente local e em produção

---

# 💡 Conceitos Aplicados

Ao longo do desenvolvimento foram aplicados conhecimentos de:

* Inteligência Artificial
* Machine Learning
* Aprendizado Supervisionado
* Regressão Linear
* Ciência de Dados
* Manipulação de Dados
* APIs REST
* Backend
* Frontend
* Flask
* Pandas
* Scikit-Learn
* JSON
* HTTP
* CORS
* Deploy em Nuvem
* Integração Cliente-Servidor
* Versionamento de Código com Git e GitHub

---

# ▶️ Como Executar Localmente

Clone o repositório

```bash
git clone <URL_DO_REPOSITORIO>
```

Acesse a pasta do projeto

```bash
cd projeto
```

Instale as dependências

```bash
pip install -r requirements.txt
```

Execute a aplicação

```bash
python app.py
```

A API ficará disponível em:

```text
http://localhost:8000
```

---

# 🚀 Melhorias Futuras

* Persistência dos dados em banco de dados.
* Autenticação de usuários.
* Histórico de consultas.
* Utilização de modelos mais robustos (Random Forest, XGBoost ou Gradient Boosting).
* Avaliação do desempenho do modelo com métricas estatísticas (MAE, MSE e R²).
* Containerização da aplicação com Docker.
* Pipeline automatizado de deploy (CI/CD).
* Documentação automática da API com Swagger/OpenAPI.

---

# 👨‍💻 Desenvolvedor

**Luis Barbudo**

Projeto desenvolvido como Trabalho de Conclusão do curso **Fundamentos de Inteligência Artificial para Análise de Dados**, demonstrando a integração entre Ciência de Dados, Machine Learning, Desenvolvimento Web e Computação em Nuvem.

---

# 📄 Licença

Este projeto foi desenvolvido para fins acadêmicos e educacionais como parte das atividades do curso **Fundamentos de Inteligência Artificial para Análise de Dados**.
