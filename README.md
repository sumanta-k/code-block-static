# How to get started with this project ?

> To run this Project

- First Clone the [repo](https://github.com/sumanta-k/code-block-static)

```bash

git clone https://github.com/sumanta-k/code-block-static

```

- Then install the `pre-requisites` packages

```bash
cd code-block-static
npm install
```

- Last command to show results

```bash
npm run dev
```

### How react-jsx is actually parsing jsx and turning them into appropriate html code.

```jsx
import ReactDOM from "react-dom/client";
const domNode = document.getElementById("root"); // inside html tag , there is a id called "root" , targeting that
const root = createRoot(domNode); // from now on react will take over the managing the DOM inside it through "domNode"
```
