## Visão Geral

Material UI é uma biblioteca de componentes React de código aberto que implementa o Material Design do Google.

## Instalação

### Instalação Padrão

Execute o seguinte comandos para adicionar o Material UI ao seu projeto:

```console
npm install @mui/material @emotion/react @emotion/styled
```

### Dependências

Note que `react` e `react-dom` são dependências paritárias, o que significa que você deve garantir que elas estejam instaladas antes de instalar o Material UI.

```json
"peerDependencies": {
  "react": "^17.0.0 || ^18.0.0",
  "react-dom": "^17.0.0 || ^18.0.0"
},
```

## Estilização

### Fonte Roboto

O Material UI usa a fonte Roboto por padrão. Você pode adicioná-la ao seu projeto através do Fontsource.

```console
npm install @fontsource/roboto
```

Então você pode importá-lo no seu ponto de entrada assim:

```js
import '@fontsource/roboto/300.css';
import '@fontsource/roboto/400.css';
import '@fontsource/roboto/500.css';
import '@fontsource/roboto/700.css';
```

### Ícones

Para usar o componente de fonte "Ícone" ou os ícones SVG Material prebuilt, você precisa primeiro instalar a fonte Material Icons.

```console
npm install @mui/icons-material
```