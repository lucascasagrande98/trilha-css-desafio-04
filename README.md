# 🎮 Desafio de Responsividade — Discord

![Discord](https://img.shields.io/badge/Discord-Desafio%20DIO-5865F2?style=for-the-badge\&logo=discord\&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge\&logo=css3\&logoColor=white)

## 📌 Sobre o projeto

Este projeto foi desenvolvido como parte de um **desafio da DIO (Digital Innovation One)**, com o objetivo de reproduzir a página inicial da plataforma **Discord**, colocando em prática os conceitos de **CSS responsivo** apresentados durante o curso.

O desafio teve como principal foco desenvolver uma página capaz de se adaptar a diferentes tamanhos de tela, proporcionando uma experiência adequada tanto em **dispositivos móveis quanto em desktops**.

Além de reproduzir a estrutura apresentada no protótipo, foram aplicadas algumas escolhas próprias de organização e implementação para desenvolver o projeto.

---

## 🎯 Objetivos do desafio

Durante o desenvolvimento, foram colocados em prática conceitos como:

* 📱 Responsividade no CSS
* 🖥️ Adaptação para diferentes tamanhos de tela
* 🧩 Flexbox
* 🗂️ CSS Grid
* 🎨 Estilização de elementos
* 🖼️ Uso e dimensionamento de imagens
* 🔤 Importação e utilização de fontes personalizadas
* ♿ Uso de atributos `alt` nas imagens
* 📐 Organização e estruturação de layouts
* 🧹 CSS Reset
* 🏗️ Estrutura semântica utilizando HTML

---

## 🖥️ Layout

A página foi desenvolvida seguindo como referência o protótipo disponibilizado pela DIO no Figma.

### 📱 Versão Mobile

O layout mobile utiliza uma estrutura vertical, com os conteúdos organizados em sequência para facilitar a navegação em telas menores.

### 💻 Versão Desktop

Em telas maiores, as seções passam a utilizar uma disposição horizontal, aproveitando melhor o espaço disponível e alternando a posição entre imagens e textos.

A adaptação é realizada através de **Media Queries**, permitindo modificar o comportamento do layout conforme a largura da tela.

---

## 🛠️ Tecnologias utilizadas

### HTML5

Utilizado para estruturar semanticamente o conteúdo da página, incluindo:

* `header`
* `main`
* `section`
* `footer`
* `h1` e `h2`
* `p`
* `img`
* `button`

### CSS3

Utilizado para toda a estilização e responsividade do projeto.

Entre os principais recursos utilizados estão:

* CSS Grid
* Flexbox
* Media Queries
* Background Images
* `object-fit`
* `max-width`
* Unidades relativas
* Pseudo-seletores
* Organização de layouts responsivos

### Google Fonts

Foram utilizadas as fontes:

* **Luckiest Guy**
* **Open Sans**

A fonte `Luckiest Guy` foi utilizada principalmente nos títulos, enquanto `Open Sans` foi utilizada nos textos da página.

---

## 📂 Estrutura do projeto

```text
📦 desafio-responsividade
│
├── 📄 index.html
│
└── 📁 assets
    │
    ├── 📁 css
    │   ├── 📄 reset.css
    │   └── 📄 style.css
    │
    └── 📁 images
        ├── 🖼️ Header-Background-mobile.png
        ├── 🖼️ Header Background.png
        ├── 🖼️ Section Image 1.png
        ├── 🖼️ Section Image 2.png
        ├── 🖼️ Section Image 3.png
        ├── 🖼️ Section Image 4.png
        └── 🖼️ Footer.svg
```

---

## 📱 Responsividade

Um dos principais objetivos do projeto foi trabalhar a adaptação do layout para diferentes dispositivos.

No CSS, foi utilizada uma **Media Query a partir de 720px** para alterar o comportamento dos elementos em telas maiores.

### Mobile

No mobile, as seções são organizadas verticalmente:

```css
main section {
    display: flex;
    flex-direction: column;
}
```

Os botões do cabeçalho também ficam empilhados:

```css
.header-buttons {
    display: flex;
    flex-direction: column;
    align-items: center;
}
```

### Desktop

Em telas maiores, as seções passam a utilizar uma disposição horizontal:

```css
@media screen and (min-width: 720px) {
    main section {
        flex-direction: row;
    }
}
```

Também foi utilizado `order` para inverter a posição da imagem em uma das seções:

```css
main section:nth-of-type(2) > .div-img {
    order: 2;
}
```

Dessa forma, o conteúdo consegue se aproximar da disposição apresentada no layout desktop do protótipo.

---

## 🧹 CSS Reset

Foi criado um arquivo separado para realizar o reset dos estilos padrões dos navegadores.

Isso permite começar o desenvolvimento com uma base mais previsível, removendo margens, paddings e outros estilos padrões aplicados pelos navegadores.

```css
html, body, div, span, applet, object, iframe,
h1, h2, h3, h4, h5, h6, p, blockquote, pre {
    margin: 0;
    padding: 0;
    border: 0;
}
```

---

## ♿ Acessibilidade

Também foram adicionados textos alternativos às imagens através do atributo `alt`.

Exemplo:

```html
<img 
    src="./assets/images/Section Image 1.png" 
    alt="Imagem mostrando uma conversa em grupo entre amigos"
>
```

Isso ajuda tecnologias assistivas, como leitores de tela, a compreenderem o conteúdo visual da página.

---

## 📚 Aprendizados

Este projeto foi uma oportunidade para consolidar conhecimentos importantes de desenvolvimento front-end, principalmente relacionados à criação de **layouts responsivos**.

Durante o desenvolvimento, pude praticar:

* Estruturação de páginas com HTML5
* Organização de arquivos CSS
* CSS Reset
* Flexbox
* CSS Grid
* Media Queries
* Responsividade
* Organização de imagens e assets
* Tipografia com Google Fonts
* Boas práticas básicas de acessibilidade
* Adaptação de layouts para diferentes dispositivos

---

## 🎨 Protótipo

O projeto foi desenvolvido tendo como referência o protótipo disponibilizado pela DIO:

**Desafio de Responsividade — Figma**

https://www.figma.com/file/NRBYrG5d4DSzObv7dpTqoM/Desafio-Responsividade---DIO

---

## 🚀 Como executar o projeto

1. Clone este repositório:

```bash
git clone <URL-DO-SEU-REPOSITORIO>
```

2. Acesse a pasta do projeto:

```bash
cd desafio-responsividade
```

3. Abra o arquivo:

```text
index.html
```

Você também pode utilizar a extensão **Live Server** no Visual Studio Code para executar o projeto durante o desenvolvimento.

---

## 👨‍💻 Autor

Desenvolvido por **Lucas Casagrande** como parte dos desafios da **DIO**.

Este projeto faz parte da minha jornada de aprendizado em **Desenvolvimento Web**, com foco na construção de interfaces utilizando HTML e CSS.
