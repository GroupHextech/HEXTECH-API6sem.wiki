**Tópicos**
* [Introdução](https://github.com/GroupHextech/HEXTECH-API6sem/wiki/Machine-Learning#introdu%C3%A7%C3%A3o)
* [Bibliotecas]()
* [Código]()
* [Materiais de apoio](https://github.com/GroupHextech/HEXTECH-API6sem/wiki/Machine-Learning#materiais-de-apoio)

---
## Introdução

### O que é?
Área da inteligência artificial que ensina os computadores a aprenderem com dados para tomarem decisões ou realizarem tarefas sem serem explicitamente programados para isso. Em vez de seguir instruções específicas, os programas de Machine Learning utilizam algoritmos que analisam dados e identificam padrões, permitindo que façam previsões ou tomem decisões com base nesses padrões. É como se os computadores fossem capazes de aprender com experiências passadas para realizar tarefas no futuro.
Funciona com base em treinamento, e para ele, usaremos um dataset (avaliações da Americanas).


### Como usaremos?
Construiremos uma rede neural para análise dessas avaliações, treinaremos ela e então usaremos o resultado (modelo) para gerar a análise.
Como primeiro teste utilizamos um agoritmo pronto chamado Multinomial Naive Bayes, ou seja, no lugar de criar as camadas da rede usaremos esse algoritmo pra testar e gerar um modelo, que também será testado. O primeiro teste foi finalizado e obtivemos acurácia de 50%, isso sem considerar classificação neutra dos comentários.

Para segundo teste, vamos usar `textblob`, que é uma biblioteca Python voltada para o processamento de dados textuais, o principal objeto de estudo do NLP. Além disso, ela tem a missão de simplificar alguns processos importantes, usando - por baixo dos panos - as bibliotecas NLTK e Pattern.

### Dataset
O dataset utilizado pode ser encontrado em [b2w-reviews01](https://github.com/americanas-tech/b2w-reviews01)

### Ambiente virtual
Recomenda-se o uso de ambiente virtual em virtude das bibliotecas necessárias, para evitar futuros conflitos. O ambiente pode ser feito da seguinte forma:

* Abra um terminal;
* Navegue até o diretório onde deseja guardar seu ambiente virtual;
* Crie o ambiente: `python -m venv <nome_do_ambiente>`;
* Ative o ambiente: `<nome_do_ambiente>\Scripts\activate`;



### Bibliotecas
Para o primeiro teste precisamos instalar e importar algumas bibliotecas. O primeiro passo é a instalação com o utiliário 'pip', para isso, basta rodar no seu terminal (com o ambiente virtual ativado, caso esteja usando um): 
```
pip install nltk pandas numpy matplotlib scikit-learn tabulate
```

Depois, no notebook do código é só rodar os imports:

```
import nltk
import re
import pandas as pd
import csv
import numpy as np
import matplotlib.pyplot as plt
from tabulate import tabulate
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.naive_bayes import MultinomialNB
from sklearn import metrics
from sklearn.model_selection import cross_val_predict, train_test_split
from IPython.display import display
```

## Código:
Para rodar arquivos tipo .ipynb (Jupyter Notebook) utilizando seu ambiente virtual como kernel, para que não tenha que instalar as bibliotecas na sua máquina, basta fazer:
* Instale o pacote 'ipykernel' no seu ambiente virtual (depois de ativar o ambiente): `pip install ipykernel`;
* Adicione o kernel do ambiente virtual ao Jupyer Notebook: `python -m ipykernel install --user --name=<nome_do_seu_kernel>`;
* Depois, basta selecionar o kernel no Jupyter ou na sua IDE. Exemplo no VS Code (caso não esteja vendo, selecionar "Select Another Kernel"):

![image](https://github.com/GroupHextech/HEXTECH-API6sem/assets/81494654/e112116a-91c8-43ba-ad62-ca5d00bfc140)

Mais informações podem ser encontradas nessa página que foi utilizada como material de referência: ["Guia completo para Usar o Virtual Environment (venv) no Python"](https://dev.to/franciscojdsjr/guia-completo-para-usar-o-virtual-environment-venv-no-python-57bo)

O código com algoritmo Naive Bayes pode ser encontrado na branch: [Início Machine Learning com Naive Bayes](https://github.com/GroupHextech/api6-back/tree/API6-27-Inicio-Machine-Learning-Naive-Bayes) 

Para rodá-lo, é necessário fazer o treinamento na sua máquina pois ainda não importamos o modelo, e para isso, basta substituir o caminho que consta no código pelo caminho onde a base está em seu computador, nesse trecho:

![image](https://github.com/GroupHextech/HEXTECH-API6sem/assets/81494654/a8f805f6-4949-483d-a451-fa976375a1bb)

Então, depois do treinamento e criação do modelo, é possível testar o algoritmo substituindo as frases desse array para qualquer uma que quiser (dentro do contexto), tendo o resultado como saída em outro array, com a cliassificação "Negative" e "Positive":

![image](https://github.com/GroupHextech/HEXTECH-API6sem/assets/81494654/1b98261d-ee59-455a-bb0f-0ba4cb9ff33f)


## Materiais de apoio
* ["Guia completo para Usar o Virtual Environment (venv) no Python"](https://dev.to/franciscojdsjr/guia-completo-para-usar-o-virtual-environment-venv-no-python-57bo)
* [Análise de sentimentos com Naive Bayes](https://imasters.com.br/desenvolvimento/analise-de-sentimentos-aprenda-de-uma-vez-por-todas-como-funciona-utilizando-dados-do-twitter)
* [TextBlob - uma alternativa para o Processamento de Linguagem Natural](https://www.alura.com.br/artigos/textblob-alternativa-para-processamento-linguagem-natural)
* [Familia Booster](https://www.datarisk.io/gradient-boosting-parte-3-xgboost-vs-lightgbm-vs-catboost/)

