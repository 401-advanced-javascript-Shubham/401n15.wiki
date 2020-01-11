Hoisting
In Javascript, variable and function declarations get “hoisted” to top of your code before it runs. When the Javascript runtime executes your code, it first reorganizes what you have written so that all variable and function definitions are at the top of their current function scope. Developers that are new to Javascript often find hoisting strange, but it is a feature of the language that cannot be disabled. Learn to use hoisting as a tool!
The Call Stack
In Javascript, every synchronous function that is called is pushed onto a stack in V8. The function on top of the stack is always the function that is currently executing. When the function that is running returns it is “popped” off a stack. This stack is referred to as a Call Stack. V8 has a single Call Stack, therefor only one function can be running at a time. The Call Stack is always printed to the screen when an error is thrown, which helps developers to trace where errors have occurred in their code.

The Callback Queue
When an asynchronous function called “foo” is invoked, it is pushed onto the V8 call stack. Then “foo” makes a call to a browser/NodeJS API and passes on a callback. Then the “foo” function returns and is popped off of the call stack, and V8 keeps on executing synchronous code. Meanwhile, the external browser/NodeJS API is still running. Once the external API has completed it’s task, it will pass any results into the callback and enqueue the callback on V8’s callback queue. Functions stored on the callback queue are not executing, they are only waiting to be put onto the call stack.

The Event Loop
The event loop is in charge of dequeueing callbacks from the V8 callback queue and pushing them on to the call stack. It has one rule for doing this. It will only push a callback on to the call stack if it is empty.

Asynchronous Testing
Testing frameworks like MochaJS, Jasmine, and Jest support testing asynchronous code by giving us a callback to invoke when our assertions are done. Tests have two seconds to call a done callback before a timeout error occurs. The testing frameworks will treat any value passed into the done callback as an error.

`// example using done in "it" tests`
`it('true should be true', (done) => {`
  `setTimeout(() => {`
    `expect(true).toBe(true)`
    `done()`
    `// done('any value`) // passing a value into done makes the test fail`
  `}, 0)`
  `// invoking done here will be a false positive`
`})`