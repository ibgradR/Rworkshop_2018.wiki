# Introduction
Dataframes and matrices are two-dimensional objects. As a consequence, they both store data in rows (horizontal) and columns (vertical). Where they differ, however, is the types of data they can store.

**Matrices** can only store a single data type (e.g., `numeric` or `character`). One source of data that is often represented as a matrix is ecological survey data (e.g., site-by-species).

**Dataframes** serve a different function; each column can store a different data type (`numeric`, `character`, `logical`, etc).

# Matrices
## Indexing matrices
Indexing in matrices (like in lists and vectors) is done with square brackets (e.g., `[]`). However, because there are two dimensions, we will have to specify the row and columns. 

Let's create a matrix from scratch to see how this works:
```R
# Create a matrix with 3 rows and 3 columns and fill them up with the numbers 1 - 9, starting with the first row
numMatrix <- matrix(1:9, nrow = 3, ncol = 3)

# Let's take a look. Note how the matrix was filled!
print(numMatrix)

# We can use the argument "byrow" to specify how we want a matrix to be filled
numMatrix <- matrix(1:9, nrow = 3, ncol = 3, byrow = TRUE)
print(numMatrix)
dim(numMatrix)
```
Let's now try to extract values from this matrix using square brackets. You will now need a comma separator within the square brackets to distinguish between the row and column you want to index. The row index always come before the column index (i.e., yourmatrix[row,column])

## Exercise 1
1. Create a 3 by 4 matrix filled with numbers 1 to 12 by column. Call this matrix `newMatrix`

2. What do you expect to get with the following operators on `newMatrix`? Make your predictions before running any code.

* `newMatrix[1,]`
* `newMatrix[1:2,]`
* `newMatrix[,1:3]`
* `newMatrix[2]`
* `newMatrix[1,]`
* `newMatrix[4,]`
* `newMatrix[,3]`


## Row and column methods
R has a number of in-built methods to handle matrices which can be useful. Let's take a look at a couple of them

```R
rowMeans(numMatrix)
colSums(numMatrix)
```

These are convenient functions, but they are essentially of the `apply` family, that is, they are functions that iteratively apply a specified function to each row or column of the matrix. We will be learning more about these sort of functions tomorrow, and learning how to write more complex ones of your own (should we want to do more tasks with our matrix).

One may also add rows and columns to an existing matrix
```R
numMatrix <- rbind(numMatrix, c(3,3,3,3))
numMatrix <- cbind(numMatrix, c(1,1,1,1))
```

# Dataframes
Because data frames are two-dimensional objects like matrices, many of the same functions are interoperable (e.g., `rbind`, `cbind`, `dim`, `colnames`, `rownames`). However, as each column in a dataframe can hold different kinds of data, one has to be a little bit more cautious when manipulating a dataframe.

## Creating a data frame from scratch
You can create a data frame from scratch using data.frame(), by inputting any number of named vectors.

```R
> fruitDatabase <- data.frame(fruit = c("apple", "banana", "blueberry", "bell pepper"),
                              colors = c("red", "yellow", "blue", "green"),
                              weights = c(1.2, 3.4, 5.6, 7.8),
                              yummy = c(TRUE, TRUE, TRUE, FALSE))

# Alternatively, these vectors may already exist separately
> fruit <- c("apple", "banana", "blueberry", "bell pepper")
> colors <- c("red", "yellow", "blue", "green")
> weights <- c(1.2, 3.4, 5.6, 7.8)
> yummy <- c(TRUE, TRUE, TRUE, FALSE)

> fruitDatabase <- data.frame(fruit, colors, weights, yummy)  
```

## Loading data frames from file
Typically you'll want to load dataframes into R from other sources, like data entry spreadsheets or databases.

To input data into R, your data has to be in a flat text format (unlike spreadsheets which have a lot of extra formatting information), meaning that the tabular format of the data is represented in a simple text file. To preserve the tabular format of the data in such text files, values in individual columns are separated by standardized characters. For example, they may be separated by commas, as is the case in a comma-seperated variable (.csv) file or separated by tabs, as is the case in a tab-delimited (.txt) file.

To ensure that R is able to "interpret" such files properly, one must thus use the right R functions. In this case, we use the `read.csv` function for comma-seperated files and `read.table` for space-delimited ones. If you unsure, you can always open up the file in a text editor to see the seperators used. 

Why are there different separators? It depends on the data. For example, your data might contain characters such as tabs or spaces that might make a `.txt` file not feasible and unreadable. In these cases, one may want to consider a comma-seperated data format.

Let's see `read.csv` and `read.table` work using some AirBNB data (http://tomslee.net/airbnb-data-collection-get-the-data). You may download them by right clicking the following links and clicking Save As [.txt][.csv]

```R
setwd("~/Desktop/") # one must tell R where to find the file!
airbnbChicagoData <- read.table('airbnb_chicago_2015-10-03.txt')

# Alternatively, one may simply specify the file path directly.
airbnbChicagoData <- read.table("~/Desktop/airbnb_chicago_2015-10-03.txt")
```

That's interesting. Let's look at the documentation for `read.table`
```R
?read.table
```
Here we see that the default separator for `read.table` seems to be any form of white space, including tabs but we can see that there are a lot of blanks (empty values) in the original file. Perhaps we have to tell `read.table` to specifically search for tabs.

```R
airbnbChicagoData <- read.table("~/Desktop/airbnb_chicago_2015-10-03.txt", sep = "\t")
airbnbChicagoData
```

We can then take a look at the data using the `head` and `tail` functions. `head` automatically prints just the first 6 rows of a data frame.

```R
head(airbnbChicagoData)
tail(airbnbChicagoData)
```

Do you notice anything strange? Here is another hair-tearing example of the default in some commonly used R functions. To specify that the first row are actually column names, you will have to use the argument `header=TRUE`. 

```R
airbnbChicagoData <- read.table("~/Desktop/airbnb_chicago_2015-10-03.txt", sep = "\t", header = TRUE)
head(airbnbChicagoData)
```
It is ideal that your variable names contain no spaces, but let's see how R deals with them!

## Exercise 3
* Import the .csv version of the same file
* To the .txt file, add a space to one of the column names and try importing it
* To the .txt file, add a tab to one of the column names and try importing it

By default `read.table` and `read.csv` will interpret strings as factors.  We'll talk a bit more about what this means and how to make sure your strings were read in properly in "Checking out your dataframe" below.    

## Checking out your dataframe
So far, we've learnt two basic functions (`head` and `tail`). Because data.frames are two-dimensional objects, they will have some of the same methods as that of matrices (e.g., `dim`, `nrow`, `ncol`).

In addition, there are a bunch of other useful functions such as `str`, which gives the structure of the data frame

```R
dim(airbnbChicagoData)
str(airbnbChicagoData)
```

You can also return a vector of column names in your data frame using the `names`. This will become incredibly useful if you want to use particular columns to subset you data






## Factors and levels
Factors are a special class of vector, where the values represent categorical values. Some examples may include  treatments in an experimental study, or species in a comparative study.

Let's take a look at the first column of our fruit database 
```R
fruitDatabase[,1]
```














You can also merge two dataframes that share entries into a single dataframe.

```R
> flavors <- c("lemon", "cherry", "raspberry", "apple")
> jellyflavors <- data.frame(colors, flavors)

> jelly.w.flavors <- merge(jellybeans, jellyflavors)
```




## 2. Loading a dataframe from a file


## 3. Dataframes from the built-in datasets package or other packages

The built-in package `datasets` contains many dataframes that can be used to try out functions.  Many other packages also come with dataframes.  To see what dataframes are available from `datasets`:

```R
> data()
```

To see all available dataframes (from base and installed packages):

```R
> data(package = .packages(all.available = T))
```

You can use a help query to find documentation for built-in datasets:

```R
> ?iris
```


# Indexing and naming vectors within dataframes

Dataframes are objects and should be assigned names according to the naming conventions we previously dicussed - avoid underscores and hyphens.  

In a dataframe, rows and columns are numbered.  Each location in a dataframe is called a cell or element and can be referred to by its numbered coordinates, which are called subscripts or indices and are surrounded by square brackets in the format [row#, column#].  So in our dataframe `jellybeans`, the index `jellybeans[3,4]` would call the element in the 3rd row and 4th column.  

By convention, when a subscript is left blank, it means 'all,' so `jellybeans[,4]` would refer to all the rows in column 4, while `jellybeans[3,]` would refer to all the columns in row 3.  Sequences and logical operators can also be used in indices.   

```R
> jellybeans[3,4]
> jellybeans[3,]
> jellybeans[,4]


```


**EXERCISE**:  Use indexing to call columns 3 and 4 of rows 1 through 3.


Rows and columns can also be assigned names.

```R
> rownames(dat) <- c("first", "second", "third")
> colnames(dat) <- c("col1", "col2", "col3")
> dimnames(dat) <- list(c("f","s","t"), c("f","s","t"))
```

The function `attach` allows variables in a dataframe to be called directly by name.  Unfortunately, use of this function can cause serious problems if variable names are duplicated in multiple dataframes.  It is good to know what `attach` does, you'll likely run across it, but avoid using it in your own work.  If you really want to use `attach` you MUST scrupulously `detach` the dataframe when you are finished with it.

Instead, use the `$` operator to refer to variables within dataframes.  For example `jellybeans$colors` will refer to the variable `colors` in the dataframe `jellybeans`.

Many functions also have an argument 'data=' which allows you to specify the dataframe to be used with the function.  We'll see some excellent examples of this in the statistics section on day 3.  You can also use embed your function inside the function `with`.

```R
> mean(jellybeans$weights)
> mean(jellybeans[,2])
> with(jellybeans, mean(weights))
### all return the same answer
```

**EXERCISE**:  

1. Find the median of all values of the variable `Length` in the dataframe `seeds`.  HINT:  We haven't learned how to find a maximum yet!  You may need to search for a help file!

2. Find the mean of all entries in the variable `Length` (dataframe `seeds`) are greater than 20.  HINT


## Negative Indexing
One cool feature of indices in R is that negative indices can be used to remove elements from vectors and rows or columns from matrices and dataframes.

```R
> z <- c(3,4,5,6,7)
> z[3]
> z[-3]
> y <- z[-3]

> datmin <- dat[-1,] # Remove the first row.
```


# Checking out your dataframe
Once you've loaded or created a dataframe, you'll want to take a look at it.  You can print it and look at the whole thing, of course, but often you might be working with datasets that are too large to make this convenient.  Let's take a look at 'chickwts'.

```R
> dim(chickwts)  # How big is this dataset?  
> class(chickwts)  # What type of object is it?

> str(chickwts)  # What is its structure?
> attributes(chickwts)
# Based on what we've learned about the $ operator,
# what do you think 'weight' and 'feed' are?

> names(chickwts)

> head(chickwts)
> tail(chickwts)
> chickwts[sample(72,10),]

> levels(chickwts$feed)
> unique(chickwts$feed)
> range(chickwts$weight)

> chickwts[order(chickwts$weight),]
> chickwts[rev(order(chickwts$weight)),]
> chickwts[order(chickwts$feed,chickwts$weight),]
```

**EXERCISE**: Take a few minutes to explore our dataset `seeds`.  How many variables does it contain?  What data types are each variable?  

Sort the dataframe `seeds` from the most seeds to the least seeds.  In the sorted data choose a sample of any 5 values of the variable `Length`.


### NAs

Sometimes you may encounter missing values in dataframes.  These are abbreviated NA and they can be a real pain.  Sometimes they might represent values that simply were not collected or calculated and sometimes they might represent errors in data reading, coercing, or calculation.  An example:

```R
> jelly6 <-c("purple", 12.3, FALSE, FALSE)
> new.beans <- rbind(jellybeans, jelly6)
# What happened here? 

> new.beans
> class(new.beans)
> class(jellybeans$colors)
> class(new.beans$colors)

> class(jellybeans$weights)
> class(new.beans$weights)

> na.omit(new.beans)

> new.beans <- na.omit(new.beans)

```


# Subsetting
Frequently you will find yourself wanting to perform operations on parts of dataframes rather than the whole thing.  There are several functions for subsetting, including `subset`, `which`, `match`, and `%in%`.

For example, returning to our example dataframe jellybeans, we may want to create a new dataframe that contains only those rows of jellybean which are yummy.  We could do this in a few different ways:

```R
> yummybeans <- jellybeans[jellybeans$yummy==T,]
> yummybeans <- jellybeans[-which(jellybeans$yummy==F),]
> yummybeans <- subset(jellybeans, jellybeans$yummy==T)
```

But what if we want to do something a little more complicated? Like pull out all the entries in `chickwts` that match a list of feed types.

```R
> good.feed <- c("soybean","sunflower")
> chickwts[which(chickwts$feed %in% good.feed),]
```

**EXERCISE**: 

1. Assign to the variable `length20seeds100` the subset of rows in the dataframe `seeds` for which `Chaparral` is greater than 15 and `Seeds` is less than 100.

2. Assign to the variable `infl2010` a vector of all `InflNo` values from 2010.  Assign to the variable `infl2011` a vector of all `InflNo` values from 2011.  Use `%in%` to find the subset of `infl2010` values that were also recorded in 2011.



Most of tomorrow will be spent on graphics and visualization, but to cap off what we've learned about dataframes, let's try out the function `plot()`.

```R
> plot(women$height,women$weight)

# What happens when you reverse the order of the arguments?

> plot(chickwts$feed,chickwts$weight)

# What happens when you reverse the order of these arguments?  Why?
```


**EXERCISE**

1. Using the dataframe `seeds` make a scatterplot with `InflNo` on the x-axis and `Seeds` on the y-axis for the subset of data collected in 2011.

2. Using the dataframe `chickwts` make a boxplot with `feed` on the x-axis and `weight` on the y-axis with only the feeds linseed, soybean, and sunflower.



## Data pipelines
![](https://upload.wikimedia.org/wikipedia/en/b/b9/MagrittePipe.jpg)
* Never edit your raw data frame directly; export intermediates or analysis-ready cleaned up data (e.g., `write.csv`, `saveRDS`)
* Try to create separate variables (with meaningful variable names) for intermediate data frames
* You can also export these intermediates with `write.csv` or `saveRDS`
* Given above, it might be useful to organize your files into subfolders, and write code that connects between them
  * `raw` / `data`
  * `source` / `code`
  * `results`
  * `figures`