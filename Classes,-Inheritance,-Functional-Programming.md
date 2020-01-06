Further reading
https://www.youtube.com/watch?v=fjJoX9F_F5g
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes
https://nodejs.org/dist/latest-v6.x/docs/api/errors.html

## Impure Function

`> var tax = .075;`
`> function calculateMealPrice( mealTotal ) {`
`>   let mealTax = (mealTotal * tax);`
`>   mealTotal += mealTax;`
`>   console.log('Tax Charged:', mealTax);`
`>   return mealTotal;`
`> }`
`> let total = calculateMealPrice( 150 )`
`> console.log(total)`

## Pure Function
`function multiply(x,y) {`
  `return x * y`
`}`
`console.log(multiply(3,5));`


`Higher Order Function`
`const arr1 = [1, 2, 3];`
`const arr2 = arr1.map(function(item) {`
  `return item * item;`
`});`
console.log(arr2); // [1,4,9]

 ## Prototypal Inheritance
`function Animal(name) {`
  `this.name = name;`
`}`
`Animal.prototype.walk = function() {}`

`function Bird(name) {`
  `// I can do all the things animals can do!`
  `Animal.call(this, name);`
`}`
`// Unlike other animals, birds can fly`
`Bird.prototype.fly = function() {}`

## The same thing with classes (much cleaner!)

`function() becomes class {}`
`call() becomes extends`
`class Animal {`
  `constructor(name) {`
    `this.name  = name;`
  `}`

  `walk() {}`
`}`

`// Thanks to 'extends', all birds can now do all things animals can`
`class Bird extends Animal {`
  `// Birds can also do their own thing.`
  `fly() {}`
`}`
***
## Error Message
// creating a smart error
class Bug extends Error {
  constructor({problem, cause, level=0, timestamp=new Date().toISOString()}){
    super(`__ERROR__ ${problem}: ${cause} (LEVEL ${level}) (TIMESTAMP ${timestamp})`)
    this.problem = problem
    this.cause = cause
    this.level = level
    this.timestamp = timestamp
  }
}

let error = new Bug({problem: 'cannot create user', cause: 'requires password'})