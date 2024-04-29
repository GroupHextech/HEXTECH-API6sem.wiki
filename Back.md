## Flask
<p>O flask segue a filosofia "customization over convention" ou seja ele não impoe uma estrutura e deixa o desenvolvedor escolher como organizar seu projeto.</p>

## Configurações Iniciais no Ambiente Windows
Os pré-requisitos básicos e ter o [Python](https://www.python.org/downloads/) 3.11 ou superior instalado e o gerenciador de pacotes [pip](https://pypi.org/project/pip/) no ambiente Windows.

## Estrutura do Nosso Projeto
- src (Pasta raiz do projeto Flask contendo o código fonte da aplicação)
  - database (Pasta para interação direta em com Mongo)
  - repositories(Pasta para manipular objetos da conexão com Mongo)
  - routes (Pasta para escrever rotas de conexão)
- app.py (Inicialização da aplicação)
- settings.py(configurações do projeto)

## Ambiente Virtual
<p> O ambiente virtual é usado para isolar projetos do resto do sistema, assim você consegue ter o projeto com todas as dependencias sem instalar as dependencia em sua maquina</p>

- Instalar ambiente virtual:
  - pip install virtualenv
- Criar o ambiente virtual:
  - python -m venv .myenv
- iniciar o ambiente virtual:
  - .myenv\Scripts\activate

## Inicialização Projeto Local Host
- Em api6-back:
  - set FLASK_APP=app.py
  - python.exe -m pip install --upgrade pip
  - pip install -r requirements.txt
- Em api6-back/src:
  - flask run
