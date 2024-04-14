# Git Submodules

![](https://skillicons.dev/icons?i=git)

### Por que usar submódulos?

No Git, você pode adicionar um submódulo a um repositório. É basicamente um repositório incorporado em seu repositório **principal**. Isso pode ser muito útil. Alguns casos de uso de submódulos:

- **Separar grandes bases de código em vários repositórios.**

    Útil se você tiver um grande projeto que contém vários subprojetos. Você pode transformar cada subprojeto em um submódulo. Dessa forma, você terá um histórico do Git mais limpo, porque os commits são específicos para um determinado submódulo.

- **Reutilizar o submódulo em vários repositórios pai.**

    Útil se você tiver vários repositórios que compartilham um componente comum. Com essa abordagem, você pode atualizar facilmente esse componente compartilhado em todos os repositórios que o adicionaram como um submódulo. Isso é muito mais conveniente do que copiar e colar o código nos repositórios.

***

### Conceitos básicos

Quando você adiciona um submódulo no Git, você não adiciona o **código** do submódulo ao repositório principal, apenas adiciona **informações sobre o submódulo** que é adicionado ao repositório principal. Essas informações descrevem qual **commit o submódulo está apontando**. Dessa forma, o **código** do submódulo não será atualizado automaticamente se o **repositório** do submódulo for atualizado. Isso é bom porque seu repositório **principal** pode não funcionar com o commit mais recente do submódulo; evita comportamentos inesperados.

***

### Adicionando um submódulo

Você pode adicionar um submódulo a um repositório desta forma:

```console
git submodule add git@github.com:path_to/submodule.git path-to-submodule
```

Com a configuração padrão, isso verificará o **código** do repositório `submodule.git` no diretório `path_to/submodule` e **adicionará informações ao repositório principal** sobre este submódulo, que contém o **commit para o qual o submódulo aponta**, que será o commit **atual** do branch padrão (geralmente o branch `master`) no momento em que este comando for executado.

Após esta operação, se você fizer um `beat, você verá dois arquivos
a lista ` to be committed`: the ` the ` the path
ao submódulo. Quando você commit e empurrar esses arquivos que você commit/push
o submódulo para a origem.

Após esta operação, se você fizer um `git status`, verá dois arquivos na lista `to be committed`: o arquivo `.gitmodules` e o caminho para o submódulo. Quando você confirma (`commit`) e envia (`push`) esses arquivos, você confirma/envia o submódulo para a origem.

***

### Obtendo o código do submódulo

Se um novo submódulo for criado por uma pessoa, as outras pessoas da equipe precisam inicializar esse submódulo. Primeiro você precisa obter a **informação** sobre o submódulo, ela é recuperada por um `git pull` normal. Se houver novos submódulos, você verá isso na saída do `git pull`. Então você terá que inicializá-los com:

```console
git submodule init
```

Isso puxará todo o **código** do submódulo e o colocará no diretório para o qual está configurado.

Se você clonou um repositório que usa submódulos, também deve executar este comando para obter o código do submódulo. Isso não é feito automaticamente pelo `git clone`. No entanto, se você adicionar a flag `--recurse-submodules`, ele fará isso.

***

### Enviando atualizações no submódulo

O submódulo é apenas um repositório separado. Se você quiser fazer alterações nele, deve fazer as alterações em seu repositório e enviá-las como em um repositório Git normal: basta executar os comandos git no diretório do submódulo. No entanto, você também deve informar ao repositório **principal** que atualizou o repositório do submódulo e fazer com que ele use o novo commit do repositório do submódulo. Porque se você fizer novos commits dentro de um submódulo, o repositório **principal** ainda apontará para o commit antigo.

Se houver alterações no repositório do submódulo e você fizer um `git status` no repositório **principal**, o submódulo estará na lista `Changes not staged for commit` e terá o texto `(modified content)` atrás dele. Isso significa que o **código** do submódulo está "checado" em um commit diferente daquele para o qual o repositório **principal está apontando**. Para fazer com que o repositório **principal aponte para** esse novo commit, você deve criar outro commit no repositório **principal**.

As próximas seções descrevem diferentes cenários para fazer isso.


#### Faça alterações dentro de um submódulo

- Navegue (`cd`) para o diretório do submódulo.
- Faça as alterações desejadas.
- Confirme (`git commit`) as alterações feitas.
- Envie (`git push`) a nova confirmação.
- Navegue (`cd`) de volta para o repositório **principal**.
- Ao executar `git status`, você verá o diretório do submódulo como modificado.
- Ao executar `git diff`, você verá os ponteiros para os commits antigos e novos.
- Quando você fizer um `git commit` no repositório principal, ele atualizará o ponteiro.


#### Atualize o ponteiro do submódulo para um commit diferente

- Navegue (`cd`) para o diretório do submódulo.
- Utilize `git checkout` para mudar para a branch/commit que deseja referenciar.
- Navegue (`cd`) de volta para o repositório principal.
- Ao executar `git status`, você verá o diretório do submódulo como modificado.
- Ao executar `git diff`, você verá os ponteiros para os commits antigos e novos.
- Quando você fizer um `git commit` no repositório principal, ele atualizará o ponteiro.


#### Se outra pessoa atualizou o ponteiro do submódulo

Se alguém atualizou um submódulo, os outros membros da equipe devem atualizar o código de seus submódulos. O comando `git pull` não faz isso automaticamente. Ele apenas recupera a **informação** de que o submódulo **está apontando** para outro **commit**, mas não atualiza o **código** do submódulo. Para atualizar o **código** de seus submódulos, você deve executar:

```console
git submodule update
```

Se um submódulo ainda não foi inicializado, adicione a flag `--init`. Se algum submódulo contiver outros submódulos, você pode adicionar a flag `--recursive` para inicializar e atualizar submódulos recursivamente.


##### O que acontece se você não executar este comando?

Se você não executar este comando, o **código** do seu submódulo estará em um commit antigo. Quando você executar `git status` no repositório **principal**, verá o submódulo na lista `Changes not staged for commit` com o texto `(modified content)` ao lado. Se você executasse `git status` **dentro** do submódulo, veria `HEAD detached at <commit-hash>`. Isso não ocorre porque você alterou o código do submódulo, mas porque o **código** dele está em um commit diferente do commit usado no repositório **principal**. Portanto, no repositório **principal**, o Git vê isso como uma alteração, mas na verdade você apenas não atualizou o submódulo. Portanto, se estiver trabalhando com submódulos, não se esqueça de mantê-los atualizados.

***

### Facilitando para todos

Às vezes, pode ser irritante esquecer de inicializar e atualizar seus submódulos. Felizmente, existem alguns truques para facilitar isso:

```console
git clone --recurse-submodules
```
    
Este comando clonará um repositório e também inicializará/atualizará todos os submódulos possíveis que o repositório possua.

```console
git pull --recurse-submodules
```
    
Este comando puxará o repositório principal e também seus submódulos.

Você pode tornar isso ainda mais fácil criando aliases:

```console
git config --global alias.clone-all 'clone --recurse-submodules'
git config --global alias.pull-all 'pull --recurse-submodules'
```