# 🚦Versionamento de Branch


Supervisionar o controle de versões de branch é uma prática vital para a criação de software em ambientes colaborativos, e o GitHub é uma plataforma de hospedagem de código-fonte que dispõe de recursos para gerir esse procedimento. O GitHub possibilita a criação de novas branch a partir da branch principal, permitindo a realização de modificações e, posteriormente, a integração dessas alterações de volta a branch principal
quando estiverem concluídas.
![Captura de tela 2023-11-27 221246](https://github.com/GroupHextech/HEXTECH-API5sem/assets/89882058/eede4032-3f42-4ef3-b7ea-343bb02455c8)


### Fluxo do GitHub

Este é um fluxo baseado no GitHub Flow e é um fluxo prático e ágil utilizado em pequenas e grandes equipes para organizar a ramificação de suas branchs. Este fluxo pode ser utilizado em qualquer projeto de software que queira estar alinhado com DevOps e CI/CD.

O fluxo funciona com quatro tipos de branchs: as branchs principal/mestre, as branchs de Hotfix, as branchs Sprint/Develop e as branchs de tarefas.

***

### Main
A branch responsável por armazenar o trabalho já finalizado, não deve receber commits durante o decorrer da sprint.


***

### Hotfix
Hotfix é um tipo de branch para resolver problemas que podem vir acontecer na "Main", deve ser aberta e resolver algum Bug específico e efetuar o merge para a Main.

***

### Sprint
Branch com base na "Main" a qual deve receber o merge de todas a Features finalizadas da Sprint, deve realizar o Merge ao final de cada entrega.

***

### Feature
Onde é desenvolvido o código de cada Feature, deve ser realizado o merge na Sprint Branch ao finalizar o desenvolvimento e fechar a mesma.