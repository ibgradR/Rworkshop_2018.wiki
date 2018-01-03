[To continue with the basics, you need to know that functions perform actions. Function names can be recognized by the parentheses that follow them: functionName(). We will go into much more detail over functions in a little bit.]

## What is a variable?

Variables are the names you assign objects to.  They hold information and, just like variables in formulas (e.g., the `x` and `y` in `x = 2*y`), they are nicknames for some to-be-determined value. In R, variable names have no meaning until you assign a value to them and can be recognized as words with no quotation marks around them.

For example, running:
```R
> grape
```
confuses R, because it has never seen that name before. It's not a thing yet, it has no value. However, you can run
```R
> grape <- "red"
```
Here we are assigning a _value_ to `grape` using an arrow `<-`, which is the _assignment operator_. Now, if you then ask R what `grape` is by printing it like before, it will tell you that `grape` is a string of characters called `"red"`.
```R
> grape
[1] "red"
```
You can overwrite variables with new values.
```R
> grape <- "green"
> grape
[1] "green"
```
You can manipulate variables.
```R
> grape <- 2 # grape is equivalent to the number 2
> grape * grape
[1] 4
> tenGrapes <- 5*grape # multiply grape by 5
> tenGrapes
[1] 10
```

**Namespace Violations** Because certain variables in base R already have special meaning assigned to them, you need to be careful what you choose as variable names.  If you are unsure, try printing the object first.  Examples include: `c`, `T`, `F`, and `NA`.


***
### PRO TIP
Typing `option+dash` in R will automatically write out `<-` complete with spaces on either side. Start getting in the habit right now, and save time from now on!
***


## What is an object?

> The entities that R creates and manipulates are known as objects. These may be variables, arrays of numbers, character strings, functions, or more general structures built from such components. 

These are some common types of objects you will encounter:
* Vectors
* Matrices
* Data Frames
* Functions

## Modes and classes

There are a certain number of types of data that R recognizes. These modes capture the fundamental properties of an object.  Common modes:
* *numeric*: numbers, which R can perform arithmetic on among other things.
* *character*: words, always designated by quotation marks. e.g., `"carrot"`.
* *factor*: categories, which R keeps a lookup table for.
* *logical*: `TRUE`, `FALSE`, and `NA`. These have special meaning to R and are returned after evaluations of the data.

In the simplest cases, an object's mode is also its class.  Other classes can exist however, like `phylo` which is a phylogenetic tree, which add additional properties on top of the mode.  For now we will stick with the simplest cases and explore class properties.

The type of object you are working with affects what functions can be performed on them. `2 + 2` means something to R, but `2 + "2"` does not. You can always use the function `class()` to discover what type of data you are working with.

These simple functions will help us explore different classes of objects: 
* `is.xxx()` where xxx is a class. This function asks: Is the object of class xxx?
* `class()` asks: What class is this object?
* `as.xxx()` can sometimes be used to coerce an object into a new class (but only if it follows certain rules).

Try these functions:
```R
> is.numeric(2)
> is.numeric("two")
> class("two")
> class(is.numeric("two")) # a function inside of another function!
```


### Numeric

As we saw with `grape`, R can do calculations with objects that are numeric.

Examples: 2, 5, 100, 3e6, pi

```R
grape # this should still be the number 2
grape*10
```

### Character

A string of text, identifiable with the quotation marks.  This is pretty barebones - there isn't a lot that R can do automatically with characters - but great if you need to take words apart and put words together again.

Example: "cat", "apple", "A sentence or something", "U.arctos"

```R
class(grape)

grapeChar <- as.character(grape) # coerce grape the number into a string which we'll store in the variable grapeChar

grapeChar
class(grapeChar)

grapeChar*10
```

### Factor

At face value, factors look like strings.  However, R treats factors like categories, generating a sort of lookup table.  You can define an order to the categories.  You can quickly rename a category and have it propagate through your data.

```R
# say we have coded up the public/private status of five universities as 1s and 0s
univ <- c(0,0,1,0,1)

is.factor(univ)
is.numeric(univ)

univFactor <- factor(univ, labels = c("private", "public"))

is.factor(univFactor)

univFactor
```

Turn to the person next to you to discuss what each line above is doing.  How is `factor()` deciding what categories our five universities are?  What happens if you coerce `univFactor` back to numeric?

### Logical

Anytime you ask R to evaluate something, you will get a `TRUE` or `FALSE` back.  You also use this to define arguments in functions, which we will come back to in the next session.  Similarly, `NA` (for "not available") represents missing numbers.

**Logical Operators**

Logical operators pose a question (e.g. is 3 greater than or equal to 10?).  R lets you know if the statement is TRUE or if it’s FALSE. Common logical operators include:

Common Logical Operators
<table>
<tr><td><</td><td>less than</td><td><=</td><td>less than or equal to</td></tr>
<tr><td>></td><td>greater than</td><td>>=</td><td>greater than or equal to</td></tr>
<tr><td>==</td><td>equals</td><td>!=</td><td>does not equal</td></tr>
<tr><td>|</td><td>or</td><td>&</td><td>and</td></tr>
</table>

Before you run the following, what is each line asking?  What do you expect the output to be?

```R
grape > 2

grape >= 2

grape == "red"

grape == "red" | grape == 2
```

## Data structures

![](http://image.slidesharecdn.com/3-r-tutorial-data-structure-151030161143-lva1-app6892/95/3-r-tutorial-data-structure-2-638.jpg?cb=1446222296)

### Vectors

Vectors are one-dimensional collection of objects - just a line of values (each one called an element). You can create vectors using the concatenate function `c()`. All components of the vector must be of the same class, so the entire vector only has one class.

```R
> a <- c(3, 6, 15, 20)
> a
[1] 3 6 15 20
> class(a)
[1] "numeric"
> a*3
[1] 9 18 45 60
```

Actions you take on vectors (like multiplying by 3) happen recursively — each element is effected in sequence.

```R
a > 5
```

You can add new things to vectors.
```R
> a <- c(a,"thing") # note, we're using a variable to rewrite itself!
> a
[1] "3" "6" "15" "20" "thing"
> class(a)
[1] "character"
> a*3
Error in a * 3 : non-numeric argument to binary operator
```
Notice that by adding a different type of data (a string instead of another numeric), you've changed the class of your vector. In other words, R no longer thinks of 3, 6, 15, and 20 as numbers but as text.

### Matrices

Matrices are 2-dimensional vectors. Like vectors, they can only have a single class. We'll explain these in more detail later.

### Arrays

Arrays are matrices in more than 2 dimensions.

### Data Frames

Data frames are matrices where the columns can be different data types (a column of strings and a column of numbers together).

```R
# a few examples data frames that come with base R
iris
mtcars
```

### Lists

Lists are collections of objects.  These objects can be anything.  The point of a list is that it can store together a bunch of different kinds of objects - strings, data frames, more lists, weird specialized objects like model outputs.  If variables are the labeled cardboard boxes you use to find your objects, lists are the garages that store those.

```R
myVector <- c(1, 2, 3)
myMatrix <- matrix(c(1, 2, 3, 4, 5, 6, 7, 8, 9), nrow=3)
myDataFrame <- data.frame(column1 = c("blue","red","green"), column2 = c(1,2,3))
myList <- list(myVector, myMatrix, myDataFrame)
myList
```

## Indexing

The function `str()` is great for exploring the structure and dimensions of your variables.

### `[ ]`

Vectors are 1-dimensional - you need one piece of information (index) to locate an element.  You can build a vector with the function `c()`.

```R
# build a vector called ten storing the values 1 through 10
ten <- c(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

# another way to do this is
ten <- c(1:10) ## this is a little shortcut to generate a sequence of numbers

# return the 6th value stored in the vector "ten"
ten[6]

# try: return both the 8th and 9th values stored in the vector "ten"
```

### `[ , ]`, `[ , , ]` and beyond

Matrices are 2-dimensional - you need two pieces of information (what row and what column) to locate an element.  Every row is a vector.  Every column is a vector.

Arrays can have more than 2 dimensions.

### `[[ ]]`

Use double brackets for lists the way that you use single brackets for vectors.

### Exercise:
```R
# the following creates a list called "stuff", containing:
#   a vector containing numbers 66 through 101
#   the word "second"
#   the data frame stored in mtcars that is built into R

stuff <- list(c(66:101),"second",mtcars)

# 1) what is the 18th element of the numeric vector?

# 2) return a vector of TRUE and FALSE corresponding to which numbers
#    in the numeric vector are less than 70 and greater than 80

```


## Scripting best practices

**Naming variables**
Don't use underscores ( _ ) or hyphens ( - ) in identifiers. Identifiers should be named according to the following conventions. The preferred form for variable names is all lower case letters and words separated with dots
 * GOOD: avg.clicks 
 * OK: avgClicks 
 * BAD: avg_Clicks

**Spacing**
Place spaces around all binary operators (=, +, -, <-, etc.). 
Do not place a space before a comma, but always place one after a comma. 

```R
# GOOD
tab.prior <- table(df[df$days.from.opt < 0, "campaign.id"])
total <- sum(x[, 1])
total <- sum(x[1, ])
```

**Indentation**
When indenting your code, use two spaces. Never use tabs or mix tabs and spaces. 

**Lastly** be consistent. Pick a style for a script and stick with it. The earlier you incorporate consistently and style into your scripting, the better.
