********************* EM CONSTRUÇÃO 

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
Como primeiro teste utilizaremos um agoritmo pronto chamado Multinomial Naive Bayes, ou seja, no lugar de criar as camadas da rede usaremos esse algoritmo pra testar e gerar um modelo, que também será testado.

### Dataset
O dataset utilizado pode ser encontrado em [b2w-reviews01](https://github.com/americanas-tech/b2w-reviews01)

### Bibliotecas
Para o primeiro teste importamos as seguintes bibliotecas:\
`from sklearn.naive_bayes import MultinomialNB`

## Materiais de apoio
* [Análise de sentimentos](https://imasters.com.br/desenvolvimento/analise-de-sentimentos-aprenda-de-uma-vez-por-todas-como-funciona-utilizando-dados-do-twitter)


