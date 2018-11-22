1. 어째서<br>
App.js가 부모component이고 <br>
MyComponent가 자식component인가?<br> 
App.js 에서 MyComponent.js를 import 하는데.

cf) 하여간 기억할 점: componentDidCatch가 부모인 App.js에 있어야함.


2. getDerivedStateFromProps를 static method로 쓰는 이유? <br>
The reason getDerivedStateFromProps is static is to discourage <br>
any side-effects during the render phase. For example, updating or <br>
using props on the instance. This isn't safe anymore with the upcoming async rendering.<br>
It is called when a component is created and each time it recieves a new props.

3. JSX로 components의 js 파일을 하나 불러와서 만들어쓰는 것

