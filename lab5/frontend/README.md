steps i did for frontend folder:-
# React using vite
1. cd lab5
2. cd frontend
3. npm create vite@latest
4. app.jsx. (deleted prev content)
5. app.jsx(made function and exported it)


 # React Component 
 1. js function that must return html contents 
 2. file msut be saved with .jsx
 3. filename must start with captital letter 
 eg. App,Book,User,Product,Productlist
 4. component can be called as html tags 
 eg <App/>,<Book/>,<User/>,<Product/>,<ProductList/>
 5. must be closed during rendering


## react Import/ Export
App.jsx
Any component
- must start wiyh capital letter
- extension must .jsx
- must return some html/ other component content

##

- rafce = arrow function shortcut
- rfce = normal function shortcut

## useState
it is a function of react package that will manage page State
(state means update on page(HTML Page) of anything like buttonclick , validation error , variable value change)
- it returns 2 things-
   1. a variable 
   2. a function

` const [ isLogin, setLogin] =  useState(False);`

` const[ count , setCount]= useState(0)`

` const[ products,setProducts]= useState([])`


## useEffect
- it is a function in a react package that will automatically execute some codes after page load .
- it also contains a dependency array that will tell how many times useEffect will execute if it is blank then it execute only once.