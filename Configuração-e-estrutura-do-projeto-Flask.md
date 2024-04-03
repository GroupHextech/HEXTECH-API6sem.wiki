## Flask
<p>O flask segue a filosofia "customization over convention" ou seja ele não impoe uma estrutura e deixa o desenvolvedor escolher como organizar seu projeto.</p>

## Configurações Iniciais no Ambiente Windows
* Os pré-requisitos básicos e ter o python 3.11 ou superior instalado e o gerenciador de pacotes pip no ambiente Windows.

## Estrutura do Nosso Projeto
- src (Pasta raiz do projeto Flask contendo o código fonte da aplicação)
  - controller (Contém controladores que gerenciam as rotas e a lógica de negócio)
    - __init__.py (Torna a pasta um módulo Python, e importa os blueprints dos controllers)
    - test.py (Define um blueprint e rotas para endpoints específicos)
  - exception (Destinada a armazenar classes de exceção personalizadas)
  - model (Pasta para modelos, representando a estrutura dos dados)
  - schema (Contém esquemas para validação de dados, geralmente usado com Marshmallow)
  - services (Serviços para lógica de negócios complexa e interação com o banco de dados)
  - utils (Utilitários e funções de ajuda comuns a várias partes do projeto)
  - __init__.py (Inicializa o pacote src, importando módulos necessários)
  - app.py (Cria e configura a instância da aplicação Flask)
- .gitignore (Especifica arquivos intencionalmente não rastreados para ignorar)
- docker-compose.yml (Define e executa aplicações Docker multi-container)
- Dockerfile (Constrói uma imagem Docker para a aplicação)
- requirements.txt (Lista todas as dependências do projeto)
- wsgi.py (Ponto de entrada para servir a aplicação usando um servidor WSGI)

![image](https://github.com/GroupHextech/HEXTECH-API6sem/assets/84921620/62497384-4119-434b-bcf2-0ad3b907d1de)

## Detalhamento do Conteúdo e Fluxo dos Arquivos
1. src/wsgi.py: Este arquivo é usado como o ponto de entrada para servir sua aplicação Flask usando um servidor WSGI. Ele importa a instância do app desrc/app.py e a executa se este arquivo for o módulo principal.

2. src/app.py: Aqui, a aplicação Flask é criada e configurada. Os CORS (Cross-Origin Resource Sharing) são habilitados para permitir solicitações de domínios cruzados. Este arquivo também registra blueprints, que são conjuntos de operações relacionadas que podem ser agrupadas.

3. src/init.py: Este arquivo torna src um pacote Python. Ele importa model e schema, que são subpacotes usados para representar e validar dados, respectivamente.

4. src/controller/init.py: Torna a pasta controller um módulo Python e importa os blueprints definidos nos arquivos dentro desta pasta. Isso facilita a organização das rotas e a lógica de negócios da aplicação.

5. src/controller/test.py: Define um blueprint para um grupo de rotas. Um blueprint é uma maneira de organizar um grupo de rotas relacionadas. Neste arquivo, uma rota '/test' é definida, que simplesmente retorna a string "Hello, World!" quando acessada.

## Fluxo de Relacionamento entre os Arquivos
1. wsgi.py é o ponto de entrada que, ao rodar, utiliza o app definido em app.py.

2. app.py cria a aplicação Flask e registra blueprints. Este arquivo é central para o funcionamento da aplicação, pois aqui os CORS são habilitados e os blueprints definidos em controller/test.py são registrados.

3. controller/test.py define rotas específicas que são acessadas pelos usuários. Os blueprints permitem modularizar a aplicação, facilitando a organização e reutilização de código.

4. Os arquivos init.py em diferentes diretórios ajudam na importação e organização dos módulos Python, permitindo que a aplicação seja estruturada de forma modular.
