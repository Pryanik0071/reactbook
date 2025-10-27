# React CLEAN without JSX in tag <script>

## Создать компонент React

```js
React.createElement("h1", null, "Hello World!");
// Hello World - дочерний элемент компонента, т.е. мы можем и 2ой компонент туда записать, а не только text
```

## Отрисовать компоненты React в html

```js
ReactDOM.render(
  React.createElement("h1", null, "Hello World!"), // Любой компонент
  document.getElementById("app") // Куда вставляем наш компонент
);
```

```js
ReactDOM.render(
  React.createElement(
    "h1",
    {
      id: "my-heading",
    },
    React.createElement(вв
      "span",
      null,
      "Hello ",
      React.createElement("em", null, "Wonderful ")
    ),
    " world!"
  ),
  document.getElementById("app")
);
```

Babel для перевода JSX в JS - позволяет не указывать постоянно createElement, а писать на чем-то похожем HTML, немного измененном
