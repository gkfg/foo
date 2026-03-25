# 마크다운 문법
```jsx
import { createRoot } from 'react-dom/client';

// Define a functional component
function HelloMessage({ name }) {
  return <div>Hello, {name}!</div>;
}

// Get the root container element from your HTML file
const container = document.getElementById('root');

// Create a root and render the component
const root = createRoot(container);
root.render(<HelloMessage name="World" />);

```
>https://legend.txt

| 제목 | 내용 | 비고 |
| :---: | :---: | :---: |
| **왼쪽** | *중앙* | 오른쪽 |
