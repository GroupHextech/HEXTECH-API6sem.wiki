## Flask
<p>O Flask segue a filosofia "customization over convention", ou seja, ele não impõe uma estrutura e deixa o desenvolvedor escolher como organizar seu projeto.</p>

## Configurações Iniciais no Ambiente Windows
Os pré-requisitos básicos e ter o [Python](https://www.python.org/downloads/) 3.11 ou superior instalado e o gerenciador de pacotes [pip](https://pypi.org/project/pip/) no ambiente Windows.

## Estrutura do Nosso Projeto
* 📂[src/]()                 (Diretório principal do projeto Flask contendo o código-fonte da aplicação)
* ├── 📁[database/]()        (Diretório para interações diretas com o MongoDB e o Firebase)
* ├── 📁[repositories/]()    (Diretório para manipular objetos de conexão com o MongoDB)
* ├── 📁[routes/]()          (Diretório para definição das rotas da aplicação)
* ├── 📄[app.py]()           (Arquivo principal para inicialização da aplicação)
* └── 📄[settings.py]()      (Arquivo de configurações do projeto)

## Ambiente Virtual
<p> O ambiente virtual é usado para isolar projetos do resto do sistema, assim você consegue ter o projeto com todas as dependências sem instalar as dependência em sua maquina</p>

- Instalar ambiente virtual:
```powershell
pip install virtualenv
```

- Criar o ambiente virtual:
```powershell
python -m venv .myenv
```

- Iniciar o ambiente virtual:
```powershell
.myenv\Scripts\activate
```

Em seguida configure a variável de ambiente `FIREBASE_CREDENTIALS`.

> Se não tiver o arquivo na máquina:
> 1. Acesse o Console do Firebase e selecione seu projeto.
> 2. No painel do projeto, clique no ícone de engrenagem (Configurações do projeto) no canto superior esquerdo.
> 3. Navegue até a aba "Contas de serviço".
> 4. Role para baixo até a seção "Chaves privadas".
> 5. Clique em "Gerar nova chave privada" ao lado do usuário da conta de serviço existente.
> 6. Isso irá gerar e baixar um arquivo `.json` para o seu computador. Este é o arquivo de credenciais que você precisa.

E configure a variável de ambiente com o caminho do arquivo `.json` com a chave privada do Firebase:
```powershell
$env:FIREBASE_CREDENTIALS = Get-Content -Raw -Path "C:\caminho\para\firebase.json"
```

## Inicialização Projeto Local Host
- Em api6-back:
```powershell
set FLASK_APP=app.py
python.exe -m pip install --upgrade pip
pip install -r requirements.txt
```

- Em api6-back/src:
```powershell
flask run
```
