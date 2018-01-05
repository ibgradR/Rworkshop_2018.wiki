Apply
================

-   [Introduction](#introduction)
-   [apply: Iterating a function over dimensions of a matrix](#apply-iterating-a-function-over-dimensions-of-a-matrix)
    -   [apply: Summary](#apply-summary)
    -   [Exercise 1: apply](#exercise-1-apply)
-   [lapply: Apply a function over a **l**ist or vector](#lapply-apply-a-function-over-a-list-or-vector)
    -   [Exercise 2: lapply](#exercise-2-lapply)
-   [sapply: The **s**implifier lapply](#sapply-the-simplifier-lapply)
-   [tapply: Apply a function over categories in your data](#tapply-apply-a-function-over-categories-in-your-data)
    -   [Exercise 3: tapply](#exercise-3-tapply)
-   [mapply: Apply a function over each element of **m**ultiple objects](#mapply-apply-a-function-over-each-element-of-multiple-objects)
-   [Extra information](#extra-information)

Introduction
------------

The `*apply` family of functions is a useful and sometimes more elegant and computationally efficient way of performing iterative tasks without having to write for loops. A lot of problems can be solved by either writing loops or using `*apply` functions, but `*apply` functions are usually the fastest way of repeating tasks over datasets structured in matrices, arrays, data frames and lists.

When we use an `*apply` function, the order of iteration is not taken into account. When it matters, you should probably be using a loop.

There are many different flavours of `*apply` (hence the asterisk) such as `apply`, `tapply`, `mapply`, `lapply` just to name a few. One of the biggest differences among them is that they have different inputs and outputs (e.g., list, matrix or arrays). Because of this, I will only be covering the general working of these functions. We will then give you a vignette of even more powerful functions that build upon the idea of `apply`

apply: Iterating a function over dimensions of a matrix
-------------------------------------------------------

`apply` is a function that takes matrices as input. To illustrate how it works, let's first create a matrix called `neo`. One example of this sort of data might be a site-by-species matrix, where the values of matrix may represent the abundance of a species at a site.

``` r
neo <- matrix(1:15, byrow = TRUE, nrow = 5)
neo
```

    ##      [,1] [,2] [,3]
    ## [1,]    1    2    3
    ## [2,]    4    5    6
    ## [3,]    7    8    9
    ## [4,]   10   11   12
    ## [5,]   13   14   15

Say that I want to find the means for each column (e.g., average abundance of species per site). I could write a `for` loop to iterate across the columns 1 to 3 and run a function on its iteration (in this case, `mean`)

``` r
# Column (site) means
neoColMeans <- rep(NA, 3)
for(i in 1:3){
   neoColMeans[i] <- mean(neo[,i])
}
neoColMeans
```

    ## [1] 7 8 9

``` r
# Row (species) means
neoRowMeans <- rep(NA, 5)
for(i in 1:5){
   neoRowMeans[i] <- mean(neo[i,])
}
neoRowMeans
```

    ## [1]  2  5  8 11 14

However, one can write this in an `apply` function. Here, all you need to provide is an argument `MARGIN =` which specifies the dimension along which `apply` will work. In this case, `MARGIN = 2` tells `apply` to implement the function over columns (whereas `MARGIN=1` works for rows).

``` r
neoRowMeans2 <- apply(neo, MARGIN = 1, FUN = mean)
neoRowMeans2
```

    ## [1]  2  5  8 11 14

``` r
neoColMeans2 <- apply(neo, MARGIN = 2, FUN = mean)
neoColMeans2
```

    ## [1] 7 8 9

You can also think of the argument `MARGIN` as the dimension that will remain in the result, i.e., if you use apply over the rows of a matrix with four rows, the result will have length four. If you use apply over the columns of a matrix with 10 columns, your result will have length 10.

``` r
#Example with more dimensions, and MARGIN=1:2
```

Apply will often work if you give it a data frame too, but the data frame will be coerced to matrix first, and this can yield unexpected results. Can you figure out what's going on in the example below?

``` r
neoDf <- data.frame(letters = c("A", "C", "B", "E", "D"),
                    numbers = 1:5)
neoDf
```

    ##   letters numbers
    ## 1       A       1
    ## 2       C       2
    ## 3       B       3
    ## 4       E       4
    ## 5       D       5

``` r
dfRowMax <- apply(X = neoDf, MARGIN = 1, FUN = max)
dfRowMax
```

    ## [1] "A" "C" "B" "E" "D"

``` r
dfColMax <- apply(X = neoDf, MARGIN = 2, FUN = max)
dfColMax
```

    ## letters numbers 
    ##     "E"     "5"

### apply: Summary

-   **Input:** matrix
-   **Output:** array, matrix or vector, depending on which value is used for `MARGIN` argument

### Exercise 1: apply

1.  Using `apply` and the "iris" dataset, find the column means, max and mins for each of the four floral traits.

``` r
data(iris)
str(iris)
```

    ## 'data.frame':    150 obs. of  5 variables:
    ##  $ Sepal.Length: num  5.1 4.9 4.7 4.6 5 5.4 4.6 5 4.4 4.9 ...
    ##  $ Sepal.Width : num  3.5 3 3.2 3.1 3.6 3.9 3.4 3.4 2.9 3.1 ...
    ##  $ Petal.Length: num  1.4 1.4 1.3 1.5 1.4 1.7 1.4 1.5 1.4 1.5 ...
    ##  $ Petal.Width : num  0.2 0.2 0.2 0.2 0.2 0.4 0.3 0.2 0.2 0.1 ...
    ##  $ Species     : Factor w/ 3 levels "setosa","versicolor",..: 1 1 1 1 1 1 1 1 1 1 ...

It turns out that this type of functions are so useful that R has built in functions that work similarly to `apply`, computing mean and sums along columns and rows:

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

lapply: Apply a function over a **l**ist or vector
--------------------------------------------------

`lapply` allows you to apply a function on each element of a vector or list you supply. Data frames are just a special type of list, so `lapply` also works on data frames.

``` r
lapply(X = 1:4, FUN = function(x){x +3}) 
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
lapply(X = list(1,2,3,4), FUN = function(x){x +3}) 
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

Notice how `lapply` produces a list where each element contains the results for each iteration? This can be quite useful if you would like to keep each result that is produced separate, (for example, they might be in different formats and so cannot be combined). However, in some cases, you might want your apply function to aggregate your data into a common object.

Because `lapply` operates over vectors, one can also iterate over vectors that consist of characters / strings. In this case, we can use the different species names to subset a dataframe

``` r
fakeData <- data.frame(Species = rep(c("A", "B", "C"), 8),
                       Phenotype = rnorm(24)) 
# Create 8 individuals each of Species A, B and C
# Assume each individual's phenotype is drawn from a normal distribution
head(fakeData)
```

    ##   Species  Phenotype
    ## 1       A -1.4963020
    ## 2       B  0.4342717
    ## 3       C -1.3088969
    ## 4       A -0.4664624
    ## 5       B  0.1271057
    ## 6       C -0.2874481

``` r
lapply(X = c("A", "B", "C"), FUN = function(x){subset(fakeData, Species == x)})
```

    ## [[1]]
    ##    Species  Phenotype
    ## 1        A -1.4963020
    ## 4        A -0.4664624
    ## 7        A -1.1742872
    ## 10       A -2.0187462
    ## 13       A  1.1192583
    ## 16       A  1.9191058
    ## 19       A  1.3240285
    ## 22       A -0.5081997
    ## 
    ## [[2]]
    ##    Species    Phenotype
    ## 2        B  0.434271664
    ## 5        B  0.127105724
    ## 8        B -0.005506779
    ## 11       B -1.318330848
    ## 14       B -2.199188996
    ## 17       B -0.094265533
    ## 20       B  0.143327797
    ## 23       B -0.228849838
    ## 
    ## [[3]]
    ##    Species   Phenotype
    ## 3        C -1.30889688
    ## 6        C -0.28744806
    ## 9        C  1.34904317
    ## 12       C -0.23616867
    ## 15       C -0.26007155
    ## 18       C  0.05800929
    ## 21       C -0.57694835
    ## 24       C -0.51191751

\[Parallelising your code

Another great feature of lapply is that is makes it really easy to parallelise your code. All computers now contain multiple CPUs, and these can all be put to work using the great multicore package.\]

### Exercise 2: lapply

Using only `lapply`:

1.  Create a list of mean `Petal.Length` for each of the species in the dataset "iris". (Hint: What should you be iterating over)

2.  Create a list of mean `weight` for different feed regimes in the dataset "chickwts"

sapply: The **s**implifier lapply
---------------------------------

`sapply` is a wrapper function of `lapply` that will simplify the results into a vector, matrix or array.

``` r
sapply(X = 1:4, FUN = function(x){x +3}) 
```

    ## [1] 4 5 6 7

``` r
sapply(X = 1:4, FUN = function(x){matrix(c(x, x+3), nrow = 1)}) 
```

    ##      [,1] [,2] [,3] [,4]
    ## [1,]    1    2    3    4
    ## [2,]    4    5    6    7

Again, there are many different versions of `apply`, and you may find some useful to your work, while others perhaps less useful. The `apply` documentation provides good explanations for how each of them work, but the overall idea of iterating over a particular vector, list or factor is a good takehome message

tapply: Apply a function over categories in your data
-----------------------------------------------------

We move on to another type of `apply` function. `tapply` is useful if you would like to iterate a function / task based on different levels of a factor (rather than rows or columns of a matrix). For example, one might have data for a particular phenotype for populations of three different species.

Let's go back to our simulated data set

``` r
head(fakeData)
```

    ##   Species  Phenotype
    ## 1       A -1.4963020
    ## 2       B  0.4342717
    ## 3       C -1.3088969
    ## 4       A -0.4664624
    ## 5       B  0.1271057
    ## 6       C -0.2874481

Suppose I would like to find the mean or max value for phenotype for each of the species. I can use the `INDEX =` argument to specify the groupings by which I would like to apply function to operate.

``` r
meanPheno <- tapply(X = fakeData$Phenotype, FUN = mean, INDEX = fakeData$Species)
meanPheno
```

    ##          A          B          C 
    ## -0.1627006 -0.3926796 -0.2217998

As we have also learnt, we can write our own custom functions if none of the base functions satisfies your needs.

``` r
myRedundantFunction <- function(x){sum(x) / length(x)}
meanPheno <- tapply(X = fakeData$Phenotype, FUN = myRedundantFunction, INDEX = fakeData$Species)
meanPheno
```

    ##          A          B          C 
    ## -0.1627006 -0.3926796 -0.2217998

### Exercise 3: tapply

1.  Using the `iris` dataset and writing your own function, calculate the difference in mean Petal.Length for each species with the mean Petal.Length across all species

mapply: Apply a function over each element of **m**ultiple objects
------------------------------------------------------------------

Extra information
-----------------

<http://stackoverflow.com/questions/3505701/r-grouping-functions-sapply-vs-lapply-vs-apply-vs-tapply-vs-by-vs-aggrega>
