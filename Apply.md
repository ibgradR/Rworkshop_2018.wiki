
-   [Introduction](#introduction)
-   [apply: Iterating a function over dimensions of a matrix](#apply-iterating-a-function-over-dimensions-of-a-matrix)
    -   [apply: Summary](#apply-summary)
    -   [Exercise 1: apply](#exercise-1-apply)
-   [lapply: Apply a function over a **L**ist or vector](#lapply-apply-a-function-over-a-list-or-vector)
    -   [Parallelising your code](#parallelising-your-code)
    -   [lapply: Summary](#lapply-summary)
    -   [Exercise 2: lapply](#exercise-2-lapply)
-   [sapply: The **S**implifier lapply](#sapply-the-simplifier-lapply)
    -   [sapply: Summary](#sapply-summary)
-   [mapply: Apply a function over each element of **M**ultiple objects](#mapply-apply-a-function-over-each-element-of-multiple-objects)
    -   [mapply: Summary](#mapply-summary)
-   [tapply: Apply a function over categories in your data](#tapply-apply-a-function-over-categories-in-your-data)
    -   [tapply: Summary](#tapply-summary)
    -   [Exercise 3: tapply](#exercise-3-tapply)
-   [by and aggregate: (other ways to) apply a function over categories of your data](#by-and-aggregate-other-ways-to-apply-a-function-over-categories-of-your-data)
    -   [Exercise 4: by and aggregate](#exercise-4-by-and-aggregate)
    -   [by and aggregate: Summary](#by-and-aggregate-summary)
-   [Extra information](#extra-information)

Introduction
------------

The `apply` family of functions is a useful and sometimes more elegant and computationally efficient way of performing iterative tasks without having to write `for`/`while` loops. A lot of problems can be solved by either writing loops or using `apply` functions, but `apply` functions are usually the fastest way of repeating tasks over data that is structured in matrices, arrays, data frames and lists.

There are many different flavours of `*apply` such as `apply`, `tapply`, `mapply`, `lapply` just to name a few. One of the biggest differences among them is that they have different inputs and outputs (*e.g.*, list, matrix or arrays).

apply: Iterating a function over dimensions of a matrix
-------------------------------------------------------

`apply` is a function that takes matrices as input. To illustrate how it works, let's first create a matrix called `mymat`. We'll reuse this morning's data frame example.

``` r
my_df <- data.frame(a = 1:5, b = 6:10,
                    c = 11:15, d = 16:20)
mymat <- as.matrix(my_df)
```

Say that I want to find the mean for each column. This morning Daniel made you write a `while` loop to do this:

``` r
# Column means

# first, create an empty vector, which will store the column sums
output <- vector()
# or output <- rep(NA, 3)

i <- 1
while (i < 5) {    
  output[i] <- mean(mymat[ , i])
  i <- i + 1
}
# vector with the means
output
```

    ## [1]  3  8 13 18

We could also write a `for` loop to iterate across columns 1 to 4 and calculate the column means on each iteration.

``` r
# first, create an empty vector, which will store the column sums
output <- vector()

# loop over columns (we know there are 4 columns)
for(colnum in 1:4){
  # sum the values in each column
  output[colnum] <- mean(mymat[,colnum])
}

# vector with the means
output
```

    ## [1]  3  8 13 18

However, one can write this with an `apply` function. Here, all you need to provide is an argument `MARGIN =` which specifies the dimension along which `apply` will work. In this case, `MARGIN = 2` tells `apply` to run the function over columns (whereas `MARGIN = 1` works for rows).

``` r
mymat.colmeans <- apply(mymat, MARGIN = 2, FUN = mean)
mymat.colmeans
```

    ##  a  b  c  d 
    ##  3  8 13 18

``` r
mymat.rowmeans <- apply(mymat, MARGIN = 1, FUN = mean)
mymat.rowmeans
```

    ## [1]  8.5  9.5 10.5 11.5 12.5

You can also think of the argument `MARGIN` as the dimension that will remain in the result. In the previous example, when we used apply with `MARGIN = 2`, the result had length 4, which is the number of **columns** in `mymat`. When we used apply with `MARGIN = 1`, the result had length 5, which is the number of **rows** in `mymat`.

------------------------------------------------------------------------

**CHALLENGE**

What do you think will happen when we use `apply` on an array with 3 (or more) dimensions?

``` r
myarray <- array(data = 1:24, dim = c(2,3,4))
myarray
```

    ## , , 1
    ## 
    ##      [,1] [,2] [,3]
    ## [1,]    1    3    5
    ## [2,]    2    4    6
    ## 
    ## , , 2
    ## 
    ##      [,1] [,2] [,3]
    ## [1,]    7    9   11
    ## [2,]    8   10   12
    ## 
    ## , , 3
    ## 
    ##      [,1] [,2] [,3]
    ## [1,]   13   15   17
    ## [2,]   14   16   18
    ## 
    ## , , 4
    ## 
    ##      [,1] [,2] [,3]
    ## [1,]   19   21   23
    ## [2,]   20   22   24

``` r
myarray.sum1 <- apply(myarray, MARGIN = 1, FUN = sum)
myarray.sum1

myarray.sum2 <- apply(myarray, MARGIN = 2, FUN = sum)
myarray.sum2

myarray.sum3 <- apply(myarray, MARGIN = 3, FUN = sum)
myarray.sum3
```

``` r
myarray.sum4 <- apply(myarray, MARGIN = 1:2, FUN = sum)
myarray.sum4
```

------------------------------------------------------------------------

Apply will often work if you give it a data frame too, but the data frame will be coerced to matrix first, and this can yield unexpected results. Can you figure out what's going on in the example below?

``` r
mydf <- data.frame(letters = c("A", "C", "B", "E", "D"),
                    numbers = 1:5)
mydf
```

    ##   letters numbers
    ## 1       A       1
    ## 2       C       2
    ## 3       B       3
    ## 4       E       4
    ## 5       D       5

``` r
df.row.max <- apply(X = mydf, MARGIN = 1, FUN = max)
df.row.max
```

    ## [1] "A" "C" "B" "E" "D"

``` r
df.col.max <- apply(X = mydf, MARGIN = 2, FUN = max)
df.col.max
```

    ## letters numbers 
    ##     "E"     "5"

**IMPORTANT:** You can also use your own functions with all of the functions in the `*apply` family!

------------------------------------------------------------------------

### apply: Summary

-   **Input:** matrix or higher dimension array
-   **Iteration:** over rows or columns (or other dimensions of an array)
-   **Output:** array, matrix or vector, depending on which value is used for `MARGIN` argument

------------------------------------------------------------------------

### Exercise 1: apply

1.  Using `apply` and the "iris" dataset, find the column means, maximum and minimum values for each of the four floral traits. **Hint:** you might want to use `iris[,-5]`, to keep only numeric columns. Or use your `NumericOnly` function from this morning!

``` r
str(iris)
```

    ## 'data.frame':    150 obs. of  5 variables:
    ##  $ Sepal.Length: num  5.1 4.9 4.7 4.6 5 5.4 4.6 5 4.4 4.9 ...
    ##  $ Sepal.Width : num  3.5 3 3.2 3.1 3.6 3.9 3.4 3.4 2.9 3.1 ...
    ##  $ Petal.Length: num  1.4 1.4 1.3 1.5 1.4 1.7 1.4 1.5 1.4 1.5 ...
    ##  $ Petal.Width : num  0.2 0.2 0.2 0.2 0.2 0.4 0.3 0.2 0.2 0.1 ...
    ##  $ Species     : Factor w/ 3 levels "setosa","versicolor",..: 1 1 1 1 1 1 1 1 1 1 ...

**SOLUTION**

``` r
col.mean <- apply(iris[,-5], MARGIN = 2, FUN = mean)
col.max <- apply(iris[,-5], MARGIN = 2, FUN = max)
col.min <- apply(iris[,-5], MARGIN = 2, FUN = min)

# or
apply(iris[,-5], MARGIN = 2, FUN = summary)

# or
MinMeanMax <- function(x) {
  c(Min = min(x), Mean = mean(x), Max = max(x))
}
apply(iris[,-5], MARGIN = 2, FUN = MinMeanMax)
```

------------------------------------------------------------------------

It turns out that this type of functions are so useful that R has built in functions that work similarly to `apply`, computing mean and sums along columns and rows. (Yes, we've been making your life harder with loops and apply all this time!)

``` r
colSums(iris[,-5])
```

    ## Sepal.Length  Sepal.Width Petal.Length  Petal.Width 
    ##        876.5        458.6        563.7        179.9

``` r
rowSums(iris[,-5])
```

    ##   [1] 10.2  9.5  9.4  9.4 10.2 11.4  9.7 10.1  8.9  9.6 10.8 10.0  9.3  8.5
    ##  [15] 11.2 12.0 11.0 10.3 11.5 10.7 10.7 10.7  9.4 10.6 10.3  9.8 10.4 10.4
    ##  [29] 10.2  9.7  9.7 10.7 10.9 11.3  9.7  9.6 10.5 10.0  8.9 10.2 10.1  8.4
    ##  [43]  9.1 10.7 11.2  9.5 10.7  9.4 10.7  9.9 16.3 15.6 16.4 13.1 15.4 14.3
    ##  [57] 15.9 11.6 15.4 13.2 11.5 14.6 13.2 15.1 13.4 15.6 14.6 13.6 14.4 13.1
    ##  [71] 15.7 14.2 15.2 14.8 14.9 15.4 15.8 16.4 14.9 12.8 12.8 12.6 13.6 15.4
    ##  [85] 14.4 15.5 16.0 14.3 14.0 13.3 13.7 15.1 13.6 11.6 13.8 14.1 14.1 14.7
    ##  [99] 11.7 13.9 18.1 15.5 18.1 16.6 17.5 19.3 13.6 18.3 16.8 19.4 16.8 16.3
    ## [113] 17.4 15.2 16.1 17.2 16.8 20.4 19.5 14.7 18.1 15.3 19.2 15.7 17.8 18.2
    ## [127] 15.6 15.8 16.9 17.6 18.2 20.1 17.0 15.7 15.7 19.1 17.7 16.8 15.6 17.5
    ## [141] 17.8 17.4 15.5 18.2 18.2 17.2 15.7 16.7 17.3 15.8

``` r
colMeans(iris[,-5])
```

    ## Sepal.Length  Sepal.Width Petal.Length  Petal.Width 
    ##     5.843333     3.057333     3.758000     1.199333

lapply: Apply a function over a **L**ist or vector
--------------------------------------------------

`lapply` allows you to apply a function on each element of a vector or list. Data frames are just a special type of list, so `lapply` also works on data frames.

``` r
myvec = 1:4
myvec.plus3 <- lapply(X = myvec, FUN = function(x){x+3}) 
myvec.plus3
```

    ## [[1]]
    ## [1] 4
    ## 
    ## [[2]]
    ## [1] 5
    ## 
    ## [[3]]
    ## [1] 6
    ## 
    ## [[4]]
    ## [1] 7

``` r
# the above is equivalent to what's below:
mylist = list(1,2,3,4)
mylist.plus3 <- lapply(X = mylist, FUN = function(x){x+3}) 
mylist.plus3
```

    ## [[1]]
    ## [1] 4
    ## 
    ## [[2]]
    ## [1] 5
    ## 
    ## [[3]]
    ## [1] 6
    ## 
    ## [[4]]
    ## [1] 7

Notice how `lapply` produces a list where each element contains the results for each iteration? This can be quite useful if you would like to keep each result that is produced separate, (for example, they might be in different formats and so cannot be combined). However, in some cases, you might want your apply function to aggregate your data into a common object (we'll see more about that soon).

Because `lapply` operates over vectors, one can also iterate over vectors that consist of characters / strings describing categories in your data. For example, one might have data for a particular phenotype for populations of three different species. In this case, we can use the different species names to subset a dataframe

``` r
fake.data <- data.frame(Species = rep(c("A", "B", "C"), 8),
                       Phenotype1 = rnorm(24),
                       Phenotype2 = rnorm(24, 10)) 
# Create 8 individuals each of Species A, B and C
# Assume each individual's phenotype is drawn from a normal distribution
head(fake.data)
```

    ##   Species Phenotype1 Phenotype2
    ## 1       A  1.3588886   9.894691
    ## 2       B -0.5153545  10.088086
    ## 3       C  0.6936639   9.459500
    ## 4       A  0.2306176  10.973441
    ## 5       B -0.2856672   8.693849
    ## 6       C -1.1713944  11.160037

``` r
fake.data.subset <- lapply(X = c("A", "B", "C"), 
                           FUN = function(x){subset(fake.data, Species == x)})
# or lapply(X = c("A", "B", "C"), 
#           FUN = function(x){fake.data[fake.data$Species == x,]})

str(fake.data.subset)
```

    ## List of 3
    ##  $ :'data.frame':    8 obs. of  3 variables:
    ##   ..$ Species   : Factor w/ 3 levels "A","B","C": 1 1 1 1 1 1 1 1
    ##   ..$ Phenotype1: num [1:8] 1.359 0.231 0.34 -0.447 0.516 ...
    ##   ..$ Phenotype2: num [1:8] 9.89 10.97 10.12 10.58 7.36 ...
    ##  $ :'data.frame':    8 obs. of  3 variables:
    ##   ..$ Species   : Factor w/ 3 levels "A","B","C": 2 2 2 2 2 2 2 2
    ##   ..$ Phenotype1: num [1:8] -0.515 -0.286 0.415 -0.131 -1.354 ...
    ##   ..$ Phenotype2: num [1:8] 10.09 8.69 10.36 9.44 9.61 ...
    ##  $ :'data.frame':    8 obs. of  3 variables:
    ##   ..$ Species   : Factor w/ 3 levels "A","B","C": 3 3 3 3 3 3 3 3
    ##   ..$ Phenotype1: num [1:8] 0.694 -1.171 1.314 1.427 -0.969 ...
    ##   ..$ Phenotype2: num [1:8] 9.46 11.16 10.56 11.14 9.46 ...

### Parallelising your code

Another great feature of lapply is that is makes it really easy to parallelise your code. All new computers now contain multiple CPUs, and these can all be put to work using the `mclapply` function from the parallel package.

``` r
#call the parallel package
library("parallel")

#show how many cores your computer has
detectCores()
```

    ## [1] 4

``` r
# call mclapply instead of lapply!
fake.data.subset2 <- mclapply(X = c("A", "B", "C"), 
      FUN = function(x){subset(fake.data, Species == x)}, 
      mc.cores = 3)
str(fake.data.subset2)
```

    ## List of 3
    ##  $ :'data.frame':    8 obs. of  3 variables:
    ##   ..$ Species   : Factor w/ 3 levels "A","B","C": 1 1 1 1 1 1 1 1
    ##   ..$ Phenotype1: num [1:8] 1.359 0.231 0.34 -0.447 0.516 ...
    ##   ..$ Phenotype2: num [1:8] 9.89 10.97 10.12 10.58 7.36 ...
    ##  $ :'data.frame':    8 obs. of  3 variables:
    ##   ..$ Species   : Factor w/ 3 levels "A","B","C": 2 2 2 2 2 2 2 2
    ##   ..$ Phenotype1: num [1:8] -0.515 -0.286 0.415 -0.131 -1.354 ...
    ##   ..$ Phenotype2: num [1:8] 10.09 8.69 10.36 9.44 9.61 ...
    ##  $ :'data.frame':    8 obs. of  3 variables:
    ##   ..$ Species   : Factor w/ 3 levels "A","B","C": 3 3 3 3 3 3 3 3
    ##   ..$ Phenotype1: num [1:8] 0.694 -1.171 1.314 1.427 -0.969 ...
    ##   ..$ Phenotype2: num [1:8] 9.46 11.16 10.56 11.14 9.46 ...

### lapply: Summary

-   **Input:** list (vector, data frame or list)
-   **Iteration:** each element of the list
-   **Output:** list

------------------------------------------------------------------------

### Exercise 2: lapply

1.  Using only `lapply`, create a list with the class of each element in the list `li`

``` r
n = c(2, 3, 5) 
s = c("aa", "bb", "cc", "dd", "ee") 
b = c(TRUE, FALSE, TRUE, FALSE, FALSE) 
li = list(n, s, b, 3)
li
```

    ## [[1]]
    ## [1] 2 3 5
    ## 
    ## [[2]]
    ## [1] "aa" "bb" "cc" "dd" "ee"
    ## 
    ## [[3]]
    ## [1]  TRUE FALSE  TRUE FALSE FALSE
    ## 
    ## [[4]]
    ## [1] 3

**SOLUTION**

``` r
lapply(li,class)
```

------------------------------------------------------------------------

sapply: The **S**implifier lapply
---------------------------------

`sapply` is a wrapper function of `lapply` that will try to simplify the results into a vector, matrix or array, instead of returning a list. Compare its results to `lapply`:

``` r
lapply(X = 1:4, FUN = function(x){x+3}) 
```

    ## [[1]]
    ## [1] 4
    ## 
    ## [[2]]
    ## [1] 5
    ## 
    ## [[3]]
    ## [1] 6
    ## 
    ## [[4]]
    ## [1] 7

``` r
lapply(X = 1:4, FUN = function(x){matrix(c(x, x+3), nrow = 1)}) 
```

    ## [[1]]
    ##      [,1] [,2]
    ## [1,]    1    4
    ## 
    ## [[2]]
    ##      [,1] [,2]
    ## [1,]    2    5
    ## 
    ## [[3]]
    ##      [,1] [,2]
    ## [1,]    3    6
    ## 
    ## [[4]]
    ##      [,1] [,2]
    ## [1,]    4    7

``` r
sapply(X = 1:4, FUN = function(x){x+3}) 
```

    ## [1] 4 5 6 7

``` r
sapply(X = 1:4, FUN = function(x){matrix(c(x, x+3), nrow = 1)}) 
```

    ##      [,1] [,2] [,3] [,4]
    ## [1,]    1    2    3    4
    ## [2,]    4    5    6    7

### sapply: Summary

-   **Input:** vector or list
-   **Iteration:** over elements of the list
-   **Output:** depends on what is the result of the function you apply. Most usually:

    -   if the result of the function is a scalar, output of `sapply` is a vector;
    -   if it is a vector with the same length, output will be an array;
    -   if it is a vector with different lengths, output will be a list.

For example:

``` r
li <- list(a = array(1:8, dim = c(2,2,2)),
           df = data.frame(let = c("A","B","C"), num = 1:3), 
           vec = 1:5,
           bool = FALSE)
li
```

    ## $a
    ## , , 1
    ## 
    ##      [,1] [,2]
    ## [1,]    1    3
    ## [2,]    2    4
    ## 
    ## , , 2
    ## 
    ##      [,1] [,2]
    ## [1,]    5    7
    ## [2,]    6    8
    ## 
    ## 
    ## $df
    ##   let num
    ## 1   A   1
    ## 2   B   2
    ## 3   C   3
    ## 
    ## $vec
    ## [1] 1 2 3 4 5
    ## 
    ## $bool
    ## [1] FALSE

``` r
sapply(li, summary)
```

    ## $a
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##    1.00    2.75    4.50    4.50    6.25    8.00 
    ## 
    ## $df
    ##  let        num     
    ##  A:1   Min.   :1.0  
    ##  B:1   1st Qu.:1.5  
    ##  C:1   Median :2.0  
    ##        Mean   :2.0  
    ##        3rd Qu.:2.5  
    ##        Max.   :3.0  
    ## 
    ## $vec
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##       1       2       3       3       4       5 
    ## 
    ## $bool
    ##    Mode   FALSE 
    ## logical       1

``` r
sapply(li, length)
```

    ##    a   df  vec bool 
    ##    8    2    5    1

mapply: Apply a function over each element of **M**ultiple objects
------------------------------------------------------------------

Say you have two lists of vectors and you want to generate a single list concatenating the elements of lists 1 and 2. You can use `mapply` for this:

``` r
li1 <- list(num1 = 1:5,
            num2 = 101:105,
            num3 = 1001:1005)

li2 <- list(num1 = 6:10,
            num2 = 106:110,
            num3 = 1006:1010)

mapply(FUN = c, li1, li2)
```

    ##       num1 num2 num3
    ##  [1,]    1  101 1001
    ##  [2,]    2  102 1002
    ##  [3,]    3  103 1003
    ##  [4,]    4  104 1004
    ##  [5,]    5  105 1005
    ##  [6,]    6  106 1006
    ##  [7,]    7  107 1007
    ##  [8,]    8  108 1008
    ##  [9,]    9  109 1009
    ## [10,]   10  110 1010

Note that by default `mapply` simplifies the result. If you want you want to keep the result as a list, use the `SIMPLIFY =` argument:

``` r
mapply(FUN = c, li1, li2, SIMPLIFY = FALSE)
```

    ## $num1
    ##  [1]  1  2  3  4  5  6  7  8  9 10
    ## 
    ## $num2
    ##  [1] 101 102 103 104 105 106 107 108 109 110
    ## 
    ## $num3
    ##  [1] 1001 1002 1003 1004 1005 1006 1007 1008 1009 1010

### mapply: Summary

-   **Input:** vectors or lists
-   **Iteration:** first elements of each input, the second elements, the third elements, and so on.
-   **Output:** vector, array or list, depending on the output of function and the `SIMPLIFY` argument

tapply: Apply a function over categories in your data
-----------------------------------------------------

We move on to another type of `*apply` function. `tapply` is useful if you would like to iterate a function / task based on different levels of a factor (rather than rows or columns of a matrix, or elements of a list).

Let's go back to our simulated data set

``` r
head(fake.data)
```

    ##   Species Phenotype1 Phenotype2
    ## 1       A  1.3588886   9.894691
    ## 2       B -0.5153545  10.088086
    ## 3       C  0.6936639   9.459500
    ## 4       A  0.2306176  10.973441
    ## 5       B -0.2856672   8.693849
    ## 6       C -1.1713944  11.160037

Suppose I would like to find the mean value for phenotype 1 for each of the species. With `tapply` I can use the `INDEX =` argument to specify a vector containing the groupings by which I would like to apply the `mean` function.

``` r
mean.pheno1 <- tapply(X = fake.data$Phenotype1, FUN = mean, INDEX = fake.data$Species)
mean.pheno1
```

    ##           A           B           C 
    ##  0.52567227 -0.01775614  0.16877660

As we have also learnt, we can write our own custom functions if none of the base functions satisfies your needs.

``` r
MyRedundantFunction <- function(x){sum(x) / length(x)}
mean.pheno1 <- tapply(X = fake.data$Phenotype1, FUN = MyRedundantFunction, INDEX = fake.data$Species)
mean.pheno1
```

    ##           A           B           C 
    ##  0.52567227 -0.01775614  0.16877660

### tapply: Summary

-   **Input:** vector
-   **Iteration:** list (or vector) of factors with the same length as the input vector
-   **Output:** array or list

------------------------------------------------------------------------

### Exercise 3: tapply

1.  Using the `iris` dataset, calculate the mean Petal.Length for each species.

**SOLUTION:**

``` r
head(iris)
tapply(X = iris$Petal.Length, INDEX = iris$Species, FUN = mean)
```

------------------------------------------------------------------------

by and aggregate: (other ways to) apply a function over categories of your data
-------------------------------------------------------------------------------

`by` and `aggregate` are other functions that allow you to apply functions to subsets of your data. Differently from `tapply`, they both take in (most commonly) data frames, instead of vectors.

------------------------------------------------------------------------

### Exercise 4: by and aggregate

What's the difference between the output of `by` and `aggregate`? Investigate them using `class()` and/or `str()`.

``` r
summary.by <- by(data = fake.data, INDICES = fake.data$Species, FUN = summary)
summary.aggregate <- aggregate(x = fake.data, by = list(species = fake.data$Species), FUN = summary)
```

**SOLUTION:**

``` r
class(summary.by)
str(summary.by)

# by returns an object of class "by", which is a list. Each element of this list corresponds to a level in the INDICES factor, and contains an array with the results of the function you applied to the data.

class(summary.aggregate)
str(summary.aggregate)

# aggregate returns a data frame. Each line in the data frame corresponds to a category from the list given in the argument by. The results of the function are output in different columns.
```

------------------------------------------------------------------------

### by and aggregate: Summary

-   **Input:** data frame
-   **Iteration:**

    -   `by`: list or vector of factors of the same length as your data
    -   `aggregate`: list of factors

-   **Output:** See ex. 4.

Again, there are many different versions of `*apply`, and you may find some useful to your work, while others perhaps less useful. The `apply` documentation provides good explanations for how each of them work, but the overall idea of iterating over a particular vector, list or factor is a good takehome message.

Extra information
-----------------

<http://stackoverflow.com/questions/3505701/r-grouping-functions-sapply-vs-lapply-vs-apply-vs-tapply-vs-by-vs-aggrega>
