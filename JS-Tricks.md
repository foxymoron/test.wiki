## Decimal Base Exponents
- a fancy way to write numbers without the trailing zeros
```javascript
for (let i = 0; i < 1e7; i++) {}

// All the below will evaluate to true
1e0 === 1;
1e1 === 10;
1e2 === 100;
1e3 === 1000;
1e4 === 10000;
1e5 === 100000;
```

## Double Asterisks (**) — Exponentiation
```javascript
2 ** 3 === Math.pow(2, 3) // 8
-(2 ** 2) === -Math.pow(2, 2) // -4
10 ** -1 === Math.pow(10, -1) // 0.1
```

## Tilde(~) — Bitwise NOT
```javascript
// The formula is actually dead simple. If an integer is K, ~K becomes -(K + 1)
~9 => -(9 + 1) => -10
~-10 => -(-10 + 1) => 9
// use cases (Checking if a value is in an Array)
// old way indexOf and -1 check
const array = [0, 1, 2, 3, 4];
if (array.indexOf(5) !== -1) // true
// new way bitwise
if (~array.indexOf(4)) // true
// new way includes
if (array.includes(3)) // true
// new way find
if (array.find(val => val === 2)) // true
```

## Double Tilde(~~) — Math.floor
```javascript
// once we put a tilde at the beginning of a number, 
// the float numbers that are on the right side of the decimal point(.) are ignored
// A single tilde(~) is a bitwise NOT for a number. 
// And it’s MSG, most significant bit, is changed from positive to negative, or from negative to positive. 
// With the result of a single tilde, we just put in an extra tilde to put it back to the original sign-number.
~5.5 => -6
~-6 => 5
~~5.5 === Math.floor(5.5) // true
```

## Double Period(..) With toString
```javascript
// converting a decimal number to a binary number
// toString is a typical way to change the decimal to the binary
5..toString(2) // '101'
Number(5).toString(2) === 5..toString(2) // true
```

## IIFE With Operators
- self executing IIFE
- You can also use any unary operator (!, +, -, ~) to self-execute a function.
```javascript
const msg = [];

// IIFE
(function() {})()

// self calling anonymous functions with unary operators
+function(){
   msg.push('Hello');
}()

-function() {
  msg.push('World');
}()

~function(){
  msg.push('!');
}()

~~function() {
  msg.push('My name');
}()

!function() {
  msg.push('is');
}()

!!function() {
  msg.push('Moon');
}()

console.log(msg.join(' ')); // Hello World ! My name is Moon
```

## Swap Two Values Without Temporary Variables
```javascript
// Solution for Integers Only 

// With mathematical operations
a = a + b
b = a - b
a = a - b

// XOR swap algorithm
a = a ^ b
b = a ^ b
a = a ^ b

// Single line swapping with addition
// no temporary variables, no arrays, only one addition, and it’s fast
// works for all numbers, never overflows, and handles edge-cases such as Infinity and NaN
a = b + (b=a, 0)

// Another single line swapping
b=a+(a=b)-b

// Single line swapping with XOR
a = a^b^(b^=(a^b))


// Solutions for All Types

// Classic one-line method
a = [b, b=a][0];

// Another tricky one-line solution Using ES6 self executing arrow functions
b = (a=>a)(a,a=b);

// Another tricky one-line solution Using ES5+ immediately invoked function
b = (function(a){ return a })(a, a=b);

// ES6+ method
[a, b] = [b, a]
```

References:
- https://medium.com/better-programming/a-list-of-interesting-operators-in-javascript-22fdacfbbce9
- https://medium.com/better-programming/how-swap-two-values-without-temporary-variables-using-javascript-8bb28f96b5f6