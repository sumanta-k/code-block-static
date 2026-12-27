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

### How react-jsx is actually working under the hood !
- it first create a root node which works as main node.
- inside of that main/root node all the other nodes(nested node) goes inside of it.
```jsx
import ReactDOM from "react-dom/client";
const domNode = document.getElementById("root"); // inside html tag , there is a id called "root" , targeting that
const root = createRoot(domNode); // from now on react will take over the managing the DOM inside it through "domNode"
```
<img width="943" height="476" alt="nestedComponents" src="https://github.com/user-attachments/assets/8d005b0b-efb0-4c9f-90e0-8c80714c5a83" />
