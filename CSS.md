Este documento serve como guia para o desenvolvimento do CSS dos projetos da Rede Livre. Como base, estão sendo usadas as seguintes referências:
* [Padrões de código CSS no WordPress](http://make.wordpress.org/core/handbook/coding-standards/css/) (*em inglês*)
* [Princípios para escrever CSS de forma consistente e idiomática](https://github.com/necolas/idiomatic-css/tree/master/translations/pt-BR). Veja também a [versão original em inglês](https://github.com/necolas/idiomatic-css).

## Formatos
* Separe cada conjunto de regras por uma linha em branco para beneficiar a legibilidade.

### Seletores
* Mantenha um seletor em cada linha.
* Evite qualificar demais seus seletores. Em vez de `div.container`, use apenas `.container`.
* Dê preferência para apenas letras minúsculas e separe palavras por hífen. Isso pode ser contornado caso opte por uma sintaxe no estilo BEM ([*Block, Element, Modifier*](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/), em inglês).
* Use nomes legíveis para seus seletores. Uma classe `.st-30` não quer dizer muita coisa.
* Use aspas duplas sempre que um seletor promover um atributo. Exemplo: `input[type="text"]`.

### Propriedades
* Para o ordenamento das propriedades, use um padrão que achar mais interessante. Alguns desenvolvedores tendem a usar as propriedades definidas em ordem alfabética, enquanto outros preferem um agrupamento por contexto (posicionamento, exibição, *box-model*, cores, tipografia e outros elementos). O importante é manter essa definição aplicada em todo o seu CSS.

```css
/* Propriedades em ordem alfabética */
.seletor {
	background-color: #ddd;
	display: block;
	font-family: Arial, sans-serif;
	font-size: 2em;
	margin-top: 1em;
	padding: 1em;
}

/* Propriedades agrupadas por 1) posicionamento + box-model e 2) cores, tipografia e demais */
.seletor {
	display: block;
	margin-top: 1em;
	padding: 1em;
	background-color: #ddd;
	font-family: Arial, sans-serif;
	font-size: 2em;
}
```

### Valores
* Use espaços entre os valores e a propriedade. Exemplo: `margin: 1em;`.
* As linhas devem sempre terminar com ponto e vírgula (`;`).
* Para valores hexadecimais, use sempre minúsculas e, quando possível, suas formas abreviadas. Exemplo: `color: #fff;`.
* Dê preferência para aspas duplas, e as use apenas quando necessário. Exemplo: `font-family: "Helvetica Neue", Arial, sans-serif;`.
* Evite atribuir medidas para valores zerados. Exemplo: `margin: 1em 0;`.
* Para valores separados por vírgulas, sempre adicione um espaço para separar as informações. Exemplo: `background-color: rgba(0, 0, 0, 0.3);`.
* Ainda no exemplo acima, sempre adicione um `0` em valores decimais.

### Comentários
```css
/* ==========================================================================
   Section comment block
   ========================================================================== */

/* Sub-section comment block
   ========================================================================== */

/**
 * Short description using Doxygen-style comment format
 *
 * The first sentence of the long description starts here and continues on this
 * line for a while finally concluding here at the end of this paragraph.
 *
 * The long description is ideal for more detailed explanations and
 * documentation. It can include example HTML, URLs, or any other information
 * that is deemed necessary or useful.
 *
 * @tag This is a tag named 'tag'
 *
 * TODO: This is a todo statement that describes an atomic task to be completed
 *   at a later date. It wraps after 80 characters and following lines are
 *   indented by 2 spaces.
 */

/* Basic comment */
```