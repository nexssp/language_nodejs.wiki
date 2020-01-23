Get the function name inside the function:

```js
function nexssFunction(){
  console.log(`Function Name: ${arguments.callee.name}`)
}

nexssFunction() // Result: Function Name: nexssFunction
```