<div align="center">

![](https://skillicons.dev/icons?i=materialui,react&perline=2)

</div>

## Visão Geral

[Material UI](https://mui.com/material-ui/getting-started/) é uma biblioteca de componentes React de código aberto que implementa o Material Design do Google.

## Instalação

### Instalação Padrão

Execute o seguinte comando para adicionar o Material UI ao seu projeto:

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

## Iniciação Rápida

Após a instalação, você pode importar qualquer componente do Material UI e começar a brincar. Por exemplo, tente alterar a propriedade "variant" no componente "Button" para "outlined" para ver como o estilo muda.

```js
import * as React from 'react';
import Button from '@mui/material/Button';

export default function ButtonUsage() {
  return <Button variant="contained">Hello world</Button>;
}
```

## Configuração Global

Como os componentes do Material UI são criados para funcionar de forma isolada, eles não requerem nenhum estilo global. Para uma melhor experiência do usuário e do desenvolvedor, recomendamos adicionar as seguintes configurações globais ao seu aplicativo.

### Meta tag responsiva

Material UI é uma biblioteca mobile-first. Isso significa que escrevemos o código para dispositivos móveis primeiro e depois adaptamos os componentes para telas maiores usando consultas de mídia CSS. Para garantir a renderização adequada e o zoom por toque em todos os dispositivos, adicione a meta tag responsiva da viewport ao seu elemento `<head>`:

```html
<meta name="viewport" content="initial-scale=1, width=device-width" />
```

## Temas e templates oficiais

Depois de escolher a sua estrutura preferida, você pode seguir para a documentação de [Templates](https://mui.com/material-ui/getting-started/templates/) e escolher uma interface de usuário pronta para integrar ao projeto.