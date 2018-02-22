
# Scala tutorial - Beginners
Source - [Lourning Journal](https://www.youtube.com/channel/UC8OU1Tc1kxiI37uXBAbTX7A) Youtube channel 
 
## Elements of functional programming

or answer of why to use functional programming
### 1. Pure functions

Example: Math.sqrt(Number) [Pseudo]

Pure functions includes only 3 things input, output, relationship without any side effect.

What is side effect ? = Math.sqrt does nothing else (even logging) than just calculating square root.

    Output is only dependent on input value
    Function doesn't modify the input value
    Function doesn't have any side effect.

### 2. Referential transparency

A function is referential transparent if it's call can be replaced by the corresponding value without changing program behavior.

E.g. Can we replace Math.sqrt(4) can be changed by 2?

var g = 10

def func(i: Int) : Int={
  g = g + 5
  return g
}

var x = func(5)
var y = func(5)

In this example func(5) can't be replaced by a single value. func doesn't qualify for referential transparency.

Why pure functions ?

    Encourages safe way of programming
    Composable
    Easy to test
        function_1 - non pure - has side effect as printing something on console which is difficult to test)
        function_2 - pure - has input and output only which can be asserted easily
    Memoizable
        Memoization is caching of deterministic functions
    Can be Lazy

### 3. First class and higher order function

**First class functions** are functions which can be treated as 'value'

    It can be assigned to a value
    It can be passed to another function

`def doubler(i:Int):Int = {i*2}'
`//Assign to a variable`
`var d = doubler(_)`

`var r = 1 to 10`

`// pass to a function`

`r.map(doubler)`

`r.map(d)`

It can be returned from a function

**Higher order functions**

A function that does at least one of the following is higher order function

    Can take one or more functions as argument
    Returns a function as result

### 4. Anonymous function


`def trippler(i : Int): Int = {i*3}`

`Anonymous (i : Int) => {i*3}:Int `

> => Function Literal

Usage of anonymous function - Only to be used once.

There might be scenarios where we want to create inline function.

// In following function return type of getFunc
// will be inferred by scala that is another function

`def getFunc(i : Int) = (i:Int) =>{`

  `def doubler(i : Int) = (i : Int) => {i*2}`
  `def trippler(i : Int) = (i : Int) =>{i*3}`

  `if(i < 5)`
    `doubler(i)`
  `else`
    `trippler(i)`
`}`

`val range = 1 to 10`

`range.map(getFunc(-4))`

`def getFuncAnonymous(i : Int) = (i:Int) =>{`
  `if(i < 5){`
    `{i*2}`
  `}else`
    `{i*3}`
`}`

`range.map(getFuncAnonymous(10))`

### 5. Immutability

Two types of variables. 'var' and 'val'. 'val' is immutable.

Benefit of immutability in case of data pipe line.

Let's say we have a data set (sales data from different time zones and sales figures) and we want to remove records with blank columns (sales figures ) and convert date column to some standard format.

If we do above requirement by modifying original data then some bug in code may permanently change original data.

Due to bug in code has corrupted data.

One way (immutable approach) to deal with above problem is converting / transforming original data to other state.

Immutable approach will suggest to program without 'var' most of the time. How?

> A functional programmer challenges every mutable use and finds immutable alternate

### 6. Recursion and tail recursion

Scala provides constructs and tricks to minimize mutability

def factorial(i:Int) : Int ={

  var v = i
  var j = 1
  while(v > 0){
    j = j * v;
    v = v - 1
  }
  return j

}

// Recursive replacement to minimize use of
// mutable variables

`def factorial_rec(i:Int) : Int = {`


`if(i==1){`

`return 1;`

`}else {`

  `return i * factorial_rec (i - 1)`

`}`

`}`

// Recursion can be optimized
// to avoid stack exception with the help of
// tail recursion (as scala provides tricks)

`def factorial_tail(n : Int, f:Int ): Int = {`

  `if(n <=0){`

    `return f`

  `}else{`

    `factorial_tail(n-1,n*f)`

  `}`

`}`
// When scala compiler sees tail recursion
// It will optimize implementation
// it to standard loop

### Other features

**Abstraction**

`def forEach(a:Array[String],f:String => Unit) = {`

`var i=0`

  `for(i <- 0 to a.length-1){`

    `f(a(i))`

  `}`

`}`

`var customer = Array("oggy","jack")`

`def f(s : String) = {`

  `print(s)`

`}`

`forEach(customer,f)`
