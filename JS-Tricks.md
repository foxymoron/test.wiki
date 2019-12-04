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