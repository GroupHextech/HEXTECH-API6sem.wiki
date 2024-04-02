# Documentação JavaScript  ![](https://skillicons.dev/icons?i=javascript&perline=2)


## Introdução

JavaScript é uma linguagem de programação amplamente utilizada no desenvolvimento web. Ela permite que você crie páginas interativas e dinâmicas, controlando o comportamento dos elementos HTML e CSS em uma página. Esta documentação tem como objetivo fornecer uma introdução clara e abrangente aos fundamentos básicos da linguagem JavaScript para iniciantes.

## Conceitos Básicos

### O que é JavaScript?

JavaScript é uma linguagem de programação de alto nível, leve e interpretada. Ela é executada no navegador do usuário, permitindo interações dinâmicas e atualizações em páginas web sem a necessidade de recarregar a página inteira.

### Como Funciona?

JavaScript adiciona comportamento às páginas web, permitindo que você manipule elementos HTML, responda a eventos do usuário, realize cálculos e muito mais. O código JavaScript é incorporado diretamente no HTML ou pode ser referenciado em arquivos externos.

### Sintaxe Básica
```javascript
// Declaração de variáveis
var nome = "João";
let idade = 25;
const PI = 3.14;

// Estrutura de controle - Condicional
if (idade >= 18) {
    console.log("Você é maior de idade.");
} else {
    console.log("Você é menor de idade.");
}

// Estrutura de controle - Loop
for (let i = 0; i < 5; i++) {
    console.log("Número: " + i);
}

// Função
function saudacao() {
    return "Olá, mundo!";
}

console.log(saudacao());
```
### Comentários

Comentários são usados para explicar o código e não são executados pelo navegador. Eles podem ser de linha única (//) ou de várias linhas (/* */).

### Variáveis

Variáveis são usadas para armazenar dados. Elas podem ser declaradas usando `var`, `let` ou `const`. `var` e `let` são variáveis mutáveis, enquanto `const` é uma variável imutável.

### Estruturas de Controle

JavaScript suporta estruturas de controle como condicionais (if-else) e loops (for, while). Essas estruturas permitem que você controle o fluxo do programa.

### Funções

Funções são blocos de código que executam uma tarefa específica. Elas podem receber parâmetros e retornar valores.

## Manipulação de Elementos HTML

JavaScript permite que você manipule elementos HTML, alterando seu conteúdo, estilo e comportamento.

### Seleção de Elementos
```javascript
// Selecionando elementos pelo ID
let elemento = document.getElementById("meuElemento");

// Selecionando elementos pela classe
let elementos = document.getElementsByClassName("minhaClasse");

// Selecionando elementos pelo seletor CSS
let elementos = document.querySelectorAll("p");
```
### Manipulação de Conteúdo
```javascript
// Alterando o conteúdo de um elemento
elemento.innerHTML = "Novo conteúdo";

// Obtendo o conteúdo de um elemento
let conteudo = elemento.innerHTML;

// Alterando o estilo de um elemento
elemento.style.color = "red";
```
### Eventos

```javascript
// Adicionando um evento de clique a um elemento
elemento.addEventListener("click", function() {
    alert("Clicou no elemento!");
});
```
## Arrays e Loops

### Arrays

Arrays são estruturas de dados que permitem armazenar vários valores em uma única variável.

```javascript
let frutas = ["Maçã", "Banana", "Laranja"];

// Acessando elementos do array
console.log(frutas[0]); // Saída: Maçã

// Adicionando elementos ao array
frutas.push("Morango");

// Removendo elementos do array
frutas.pop();
```

### Loops
Loops permitem que você execute um bloco de código várias vezes.

```javascript
// Loop for
for (let i = 0; i < frutas.length; i++) {
    console.log(frutas[i]);
}

// Loop forEach
frutas.forEach(function(fruta) {
    console.log(fruta);
});
```
## Manipulação de Formulários

JavaScript pode ser usado para validar e processar dados de formulários HTML.

### Validação de Formulários

```javascript
function validarFormulario() {
    let nome = document.getElementById("nome").value;
    if (nome === "") {
        alert("Por favor, preencha o campo nome.");
        return false;
    }
    return true;
}
```
### Enviando Dados do Formulário

```javascript
document.getElementById("meuFormulario").addEventListener("submit", function(event) {
    event.preventDefault(); // Impede o envio padrão do formulário
    let nome = document.getElementById("nome").value;
    let email = document.getElementById("email").value;
    // Processar os dados do formulário
});
```

## Conclusão

Esta documentação cobre os conceitos básicos da linguagem JavaScript, desde sintaxe básica até manipulação de elementos HTML, arrays, loops e formulários. 