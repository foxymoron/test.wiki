
## Chaining assignments on object
```javascript
var foo = {n: 1};
var bar = foo;

foo.x = foo = {n: 2};

foo.x // -> undefined
foo   // -> {n: 2}
bar   // -> {n: 1, x: {n: 2}}

// Foo and bar references the same object {n: 1}, and lvalues are resolved before assignations. 
// foo = {n: 2} is creating a new object, and so foo is updated to reference that new object. 
// The trick here is foo in foo.x = ... as a lvalue was resolved beforehand 
// and still reference the old foo = {n: 1} object and update it by adding the x value. 
// After that chain assignments, bar still reference the old foo object, 
// but foo reference the new {n: 2} object, where x is not existing.
```

## Arrow functions
```javascript
let f = () => {
  this.a = 1;
};
new f(); // -> TypeError: f is not a constructor

// Arrow functions cannot be used as constructors and will throw an error when used with new. 
// Because has a lexical this, and do not have a prototype property, so it would not make much sense.

let f = () => arguments;
f("a"); // -> Uncaught ReferenceError: arguments is not defined

// Arrow functions are a lightweight version of regular functions with a focus on being short and lexical this. 
// At the same time arrow functions do not provide a binding for the arguments object.
```

## Tricky return
```javascript
(function() {
  return
  {
    b: 10;
  }
})(); // -> undefined

// return and the returned expression must be in the same line
// This is because of a concept called Automatic Semicolon Insertion, 
// which automagically inserts semicolons after most newlines
```

## Magically increasing numbers
```javascript
999999999999999; // -> 999999999999999
9999999999999999; // -> 10000000000000000

10000000000000000; // -> 10000000000000000
10000000000000000 + 1; // -> 10000000000000000
10000000000000000 + 1.1; // -> 10000000000000002

// This is caused by IEEE 754-2008 standard for Binary Floating-Point Arithmetic. 
// At this scale, it rounds to the nearest even number
```

## Insidious try..catch
```javascript
(() => {
  try {
    return 2;
  } finally {
    return 3;
  }
})();
// -> 3

// If the return in the try block is reached, 
// it transfers control to the finally block, 
// and the function eventually returns normally (not a throw).

// If an exception occurs, but then the code reaches a return from the catch block, 
// control is transferred to the finally block and the function eventually returns normally (not a throw).

// it's best to avoid using return in finally
```

## Labels
```javascript
foo: {
  console.log("first");
  break foo;
  console.log("second");
}
// > first
// -> undefined
```

## Dots and spreading
```javascript
[...[..."..."]].length; // -> 3
```

## Destructuring with default values
```javascript
let x, { x: y = 1 } = { x };
y; // -> 1
```

## a constructor property
```javascript
const c = "constructor";
c[c][c]('console.log("WTF?")')(); // > WTF?

// c.constructor.constructor
// Call the Function constructor and pass the body of new function as an argument
// call this anonymous function The result is console-logging a string 'WTF?'
```

## call call call
```javascript
console.log.call.call.call.call.call.apply(a => a, [1, 2]); // 2
```

## Calling functions with backticks
```javascript
function f(...args) {
  return args;
}
f(1, 2, 3); // -> [ 1, 2, 3 ]

// you can call any function with backticks (Tagged template literals)
f`true is ${true}, false is ${false}, array is ${[1, 2, 3]}`;
// -> [ [ 'true is ', ', false is ', ', array is ', '' ],
// ->   true,
// ->   false,
// ->   [ 1, 2, 3 ] ]
```

## Comparison of three numbers
```javascript
1 < 2 < 3; // -> true
3 > 2 > 1; // -> false

// 1 < 2 < 3; // 1 < 2 -> true
// true < 3; // true -> 1
// 1 < 3; // -> true

// 3 > 2 > 1; // 3 > 2 -> true
// true > 1; // true -> 1
// 1 > 1; // -> false
```

## Minimal value is greater than zero
```javascript
Number.MIN_VALUE > 0; // -> true
// Number.MIN_VALUE is 5e-324, i.e. the smallest positive number that can be represented within float precision, 
// i.e. that's as close as you can get to zero. It defines the best resolution that floats can give you.
```

## Trailing commas in array
```javascript
let a = [, , ,];
a.length; // -> 3
a.toString(); // -> ',,'
```

## FAIL
```javascript
(![] + [])[+[]] +
  (![] + [])[+!+[]] +
  ([![]] + [][[]])[+!+[] + [+[]]] +
  (![] + [])[!+[] + !+[]]; // -> fail

// ![] + []; // -> 'false'
// ![]; // -> false
// "false"[0]; // -> 'f'
// i in fail is grabbed by generating the string 'falseundefined' and grabbing the element on index ['10']
```

## BANANA
```javascript
('b' + 'a' + + 'a' + 'a').toLowerCase(); // banana
// +'a' evaluates to NaN and then remaining are concatenated and lowercased
```

## Adding arrays
```javascript
[1,2,3] + [4,5,6]; // 1,2,34,5,6
// array's toString method is called before addition, then concatenate strings
```

## parseInt() function
```javascript
parseInt(null, 24); // 23
parseInt('unll',24)); // NaN 

// null is converted to the string "null" and then converted to a number with base 24. 
// The letter "n" is added to the numeral in base 24. 
// base-24 system: 0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F,G,H,I,J,K,L,M,N
// The value of the letter "n" in this number system is 23. Hence the result is printed as 23.
// parseInt will continue parsing character-by-character until it hits a character it doesn't know.
// 'unll' is a random word will return 'NaN' as the character 'u' is unknown to the base 24 number system.

parseInt(0.000001); // -> 0
parseInt(0.0000001); // -> 1
parseInt(1 / 1999999); // -> 5

// ParseInt takes a string argument and returns an integer of the specified radix. 
// ParseInt also strips anything after and including the first non-digit in the string parameter.
// 0.000001 is converted to a string "0.000001" and the parseInt returns 0.
// When 0.0000001 is converted to a string it is treated as "1e-7" and hence parseInt returns 1.
// 1/1999999 is interpreted as 5.00000250000125e-7 and parseInt returns 5.
```

## floating point precision
```javascript
0.1 + 0.2 === 0.3; // false, actually its equal to 0.30000000000000004

// constants 0.2 and 0.3 in your program are actually approximations to their true values
// closest double to 0.2 is larger than the rational number 0.2 
// but that the closest double to 0.3 is smaller than the rational number 0.3. 
// Hence, the sum of 0.1 and 0.2 winds up being larger than the rational number 0.3
// This problem is so known that there is even a website called 0.30000000000000004.com. 
// It occurs in every language that uses floating-point math, not just JavaScript.

// avoid === or == floating point numbers
// instead try to use
if (abs(x - y) < toleranceValue) { ... }
```

## Object APIs
```javascript
// Object.entries
const credits = { producer: 'John', director: 'Jane', assistant: 'Peter' };
const arr = Object.entries(credits);
console.log(arr);

/** Output:
[ [ 'producer', 'John' ],
  [ 'director', 'Jane' ],
  [ 'assistant', 'Peter' ]
]
**/

// Object.values
const credits = { producer: 'John', director: 'Jane', assistant: 'Peter' };
const arr = Object.values(credits);
console.log(arr);

/** Output:
[ 'John', 'Jane', 'Peter' ]
**/

// @primer: Object.entries and Object.values are useful. Now we don't have to do Object.keys(obj).forEach(o => obj[o])
```

## Converting a String into a Number
```javascript
// longhand
const num1 = parseInt('100');
const num2 =  parseFloat('100.01');

// Shorthand
const num1 = +'100'; // converts to int data type
const num2 =  +'100.01'; // converts to float data type

// @primer: handy replacement for quick conversion without parseInt, parseFloat
```

## Decimal Base Exponents
```javascript
// a fancy way to write numbers without the trailing zeros
for (let i = 0; i < 1e7; i++) {}

// All the below will evaluate to true
1e0 === 1;
1e1 === 10;
1e2 === 100;
1e3 === 1000;
1e4 === 10000;
1e5 === 100000;
2e7 === 20000000;

// @primer: handy replacement to write numbers without trailing zeros
```

## Double Asterisks (**) — Exponentiation
```javascript
2 ** 3 === Math.pow(2, 3) // 8
-(2 ** 2) === -Math.pow(2, 2) // -4
10 ** -1 === Math.pow(10, -1) // 0.1

// @primer: handy replacement for Math.pow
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

// @primer: useful for checking if a value is in an Array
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

// @primer: its a handy replacement for Math.floor and faster also
```

## Double Period(..) With toString
```javascript
// converting a decimal number to a binary number
// toString is a typical way to change the decimal to the binary
5..toString(2) // '101'
Number(5).toString(2) === 5..toString(2) // true

// @primer: useful for converting decimal to binary string
```

## IIFE With Operators
```javascript
const msg = [];

// self executing IIFE
(function() {})()

// self calling anonymous functions with unary operators
// You can also use any unary operator (!, +, -, ~) to self-execute a function.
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
- https://github.com/denysdovhan/wtfjs/blob/master/README.md
- https://medium.com/better-programming/a-list-of-interesting-operators-in-javascript-22fdacfbbce9
- https://medium.com/better-programming/how-swap-two-values-without-temporary-variables-using-javascript-8bb28f96b5f6