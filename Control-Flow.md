Control flow
================

Introduction
------------

Computer programs and scripts are meant to help you to process a lot of information faster than you would without a computer. Basically, you want to say "Computer, do research for me", and get the results. However, you have to be a lot more specific with the set of instructions you give the computer. When giving complicated instructions to the computer there are three "commands" that become especially powerful: **if**, **while** and **for**.

For comparison, you could have a very simple request for a librarian:

'I would like to check out The Origin of Species.'

Or a more complicated request:

'I would like a list of papers and books authored by Darwin while he wasn't a Fellow of the Royal Society. For each book, if more than one edition exists, please include the date of the last edition available.'

We will learn the **R** equivalent to the 'instructions' normally given in spoken language as **if**, **while** and **for** (and a few others).

Basically, we are interested in what is called *control flow*. This is the sequence in which statements, expressions and function calls are evaluated in a code. A code is written in a linear fashion that can be read from top to bottom. However, it isn't what happens when there are loops and conditions affecting the order in which each line of code is interpreted by the computer. For example, loops allow one to write few lines of code and give many instructions that are fairly similar. They are an effective way of automating repetitive tasks. In the example above, we asked the librarian to do a repetitive task for each book (check the last edition available).

`if`/`else` statements
----------------------

Syntax:

``` r
code.before
if( condition ){
  expression1
  etc
}
code.after
```

Explanation: `expression1` and `etc` will be interpreted *only* when `condition` is `TRUE`, but will be ignored when it is `FALSE`. Thus, when the condition is `FALSE` the computer will evaluate `code.before` and then `code.after`.

**Note:**

> 1.  Curly braces `{ }` are used to define code chunks
> 2.  Indentation/tabulation really helps to keep your code organized and readable when within `if else` and loops 
> 3. `condition` is normally a logical operation, recall logicals from Day 1

**Example:**

``` r
grade <- runif(n = 1, min = 0, max = 10)
grade
```

    ## [1] 4.895947

``` r
if( grade >=6 ){
  letter.grade <- "Pass"
}
```

**Exercise 1:**
Gerenerate a random number between -100 and 100. If the number is positive print its square root. (Hint: look up `sqrt`)

<!--
x <- runif(n=1, min = -100, max = 100) 
if( x>0 ){
  sqrt(x)
}
-->

**Exercise 2:** 
If an object is not numeric, return the message: "object is not numeric.". Test your `if` statement creating two objects, one of class numeric and another of class character.

<!--

obj<-"l"

if(class(obj)!="numeric"){
  message("object not numeric")
}

if(!is.numeric(obj)) message("same")
-->

**`else`**
----
Syntax:

``` r
code.before
if( condition ){
  expressions1
} else{
  expressions2
}
code.after
```

Explanation: same as before, `expressions1` will only run when the condition is `TRUE`. However, `expressions2` will only be interpreted by the computer when the condition is `FALSE`.

**Example:**

``` r
grade <- runif(n = 1, min = 0, max = 10)
grade
```

    ## [1] 5.971211

``` r
if( grade >=7 ){
  letter.grade <- "Pass"
} else{ 
  letter.grade <- "Not Pass"
}
letter.grade
```

    ## [1] "Not Pass"

**Exercise 3**
Check if an integer number is odd or even and return a message with the answer. Note: the operator `%%` gives the remainder of a division such that `15 %% 10` returns `5`.

**else if**
Syntax:

``` r
if( condition ){
  expressions1
} else if(condition2){
  expressions2
} else{
  expressions3
}
```

**Example:**

``` r
grade <- runif(n = 1, min = 0, max = 10)
grade
```

    ## [1] 2.751386

``` r
if( grade >=9 ){
  letter.grade <- "A"
} else if( grade >=8){ 
  letter.grade <- "B"
} else if(grade >=7){
  letter.grade <- "C"
} else if(grade >=6){
  letter.grade <- "D"
} else{
  letter.grade <- "F"
}
letter.grade
```

    ## [1] "F"

`while` loops
-------------

Syntax:

``` r
while( condition ){
  expression1
  expression2
  etc
}
```

In a `while` loop the expressions run (from top to bottom) if the condition is `TRUE`. After running the last expression within the loop, `condition` is verified again and the loop restarts if it continues to be `TRUE`. Thus the loop will continue to run until the condition presented becomes false.

**Examples**

``` r
x <- 5
while( x > 1 ){
  x <- x-1
}
# What is happening with "x" here?
```

```r
my_df <- data.frame(a = 1:5, b = 6:10,
                   c = 11:15, d = 16:20)
my_df
```

    ##   a  b  c  d
    ## 1 1  6 11 16
    ## 2 2  7 12 17
    ## 3 3  8 13 18
    ## 4 4  9 14 19
    ## 5 5 10 15 20

```r
output <- vector()    
i <- 1
while (i < 5) {    
  output[i] <- mean(my_df[ , i])
  i <- i + 1
}
output
```


``` r
i <- 1
max <- ncol(iris)
while( i <=  max){
  class( iris[,i] )
  i <- i + 1
}
```

    ## [1] "numeric"
    ## [1] "numeric"
    ## [1] "numeric"
    ## [1] "numeric"
    ## [1] "factor"

**Exercise 4**
Use a while loop to print all multiples of 5 from 5 to 50.

`for` loops
-----------

Syntax:

``` r
for (variable in sequence){
  body
}
```

Every `for` loop has two fundamental components:

1. **sequence**: this determines what to loop over: each run of the `for` loop will assign `variable` to a different value from `sequence`.
1. **body**: this is the code that does the work. It's run repeatedly, each time with a different value for `variable`.

**Examples**

``` r
for(x in 1:5){
  print(x)
}
```

    ## [1] 1
    ## [1] 2
    ## [1] 3
    ## [1] 4
    ## [1] 5

``` r
max <- ncol(iris)
for(i in 1:max){
  aux <- class( iris[,i] )
  print( aux )
}
```

    ## [1] "numeric"
    ## [1] "numeric"
    ## [1] "numeric"
    ## [1] "numeric"
    ## [1] "factor"

When performing more complicated tasks within a loop it is important to consider what it is going to be the output:

1. **output**: Everything object that update within your `for` loop will be changed after the for loop is done (this is different from giving a variable as an argument of a function). This can be important for the efficiency of your code. To improve your code, you should allocate sufficient space for the output before you start the loop. For example, if you grow the `for` loop at each iteration using `c()` (for example), your `for` loop will be very slow.

**Example** Get the first 10 elements of the Fibonacci sequence

``` r
n <- 10
fib <- rep(x = NA, times = n)
for(i in 1:n){
  if(i>2){
    fib[i]<- fib[i-1] + fib[i-2]
  } else
    fib[i]<-1
}
```

    ##  [1]  1  1  2  3  5  8 13 21 34 55

**Exercise 5**
Use a for loop to print all multiples of 5 from 5 to 50.

**Example of nested `for` loops**

```r
mat <- matrix(nrow = 3, ncol = 3)
for(i in 1:3){
  for(j in 1:3){
     mat[i,j]<-i*j
  }
}
mat
```

    ## [,1] [,2] [,3]
    ## [1,]    1    2    3
    ## [2,]    2    4    6
    ## [3,]    3    6    9