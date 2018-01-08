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
Let's now try to extract values from this matrix using square brackets. You will now need a comma separator within the square brackets to distinguish between the row and column you want to index. The row index always come before the column index (i.e., yourmatrix[row,column]) By convention, when a subscript is left blank, it means 'all,' so `yourmatrix[,4]` would refer to all the rows in column 4, while `yourmatrix[3,]` would refer to all the columns in row 3. Sequences and logical operators can also be used in indices.

**EXERCISE**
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
> numMatrix <- rbind(numMatrix, c(3,3,3,3))
> numMatrix <- cbind(numMatrix, c(1,1,1,1))
```

Or even transpose matrices
```{R}
> t(numMatrix)
```

## Rownames and colnames
Matrices are typically used to contain `numeric` objects. But what happens if we still want some information to be associated with the rows and columns of the matrix.

```{R}
> rownames(numMatrix) <- paste("site", LETTERS[1:4])
> colnames(numMatrix) <- paste("species", LETTERS[1:4])
```

## Coercion
One can convert data frame and `dist` objects into a matrix using the `as.matrix` function. We will explore this in more detail in the review exercises tomorrow.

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

Let's see `read.csv` and `read.table` work using some AirBNB data (http://tomslee.net/airbnb-data-collection-get-the-data). You may download them by right clicking the following links and clicking Save As [[.txt file]](https://raw.githubusercontent.com/ibgradR/Rworkshop_2018/master/datasets/airbnb_chicago_2015-10-03.txt)[[.csv file]](https://raw.githubusercontent.com/ibgradR/Rworkshop_2018/master/datasets/airbnb_chicago_2015-10-03.csv)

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

**EXERCISE**
* Import the .csv version of the same file
* To the .txt file, add a space to one of the column names and try importing it
* To the .txt file, add a tab to one of the column names and try importing it

## Built-in datasets
R, and its many associated packages, also has many in-built datasets(https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/00Index.html). Typically, these datasets are extremely well curated, and used to demonstrate the usage of various functions in R. As such, they are often referred to within the help documentation of functions. To load a data set, we use the `data` function. 

```{R}
> data() # This shows what is available in base R, and the packages that you have loaded
> data(iris)
> print(iris)
> data(mtcars)
> print(mtcars)
```

## Checking out your data frame
So far, we've learnt two basic functions (`head` and `tail`). Because data.frames are two-dimensional objects, they will have some of the same methods as that of matrices (e.g., `dim`, `nrow`, `ncol`).

In addition, there are a bunch of other useful functions such as `str`, which gives the structure of the data frame

```{R}
> class(airbnbChicagoData)
> dim(airbnbChicagoData)
> str(airbnbChicagoData)
```

These are probably the most useful diagnostic functions in your R toolbox! Whenever you are getting any errors of any sort, it is quite often because your input is not in the right format (or typos).

You can also return a vector of column names in your data frame using the `names`. This will become incredibly useful if you want to use particular columns to subset you data

```{R}
> names(airbnbChicagoData)
```

## Indexing with dataframes
Dataframes are objects and should be assigned names according to the naming conventions we previously discussed - avoid underscores and hyphens.

Similar to matrices, each location in a dataframe is called a cell or element and can be referred to by its numbered coordinates, which are called subscripts or indices and are surrounded by square brackets in the format [row, column].

```R
> airbnbChicagoData[,1]
> airbnbChicagoData[1:2,]
```

One cool feature of indices in R is that negative indices can be used to remove elements from vectors and rows or columns from matrices and dataframes. However, this is not recommended as it is an example of HARD CODING. If, for some reason, there has been changes to the original data frame regarding the order or number of columns, your code will break!! We will go through some strategies to deal with this in the Subsetting section below.

```R
> airbnbChicagoData[-1,]
> airbnbChicagoData[,-3]
```

Because each column has an associated name, we have ANOTHER way by which we can index particular columns in a dataframe. To do this, we use the `$` operator to refer to variables within dataframes.  For example `airbnbChicagoData$neighborhood` will refer to the variable `neighborhood` in the dataframe `airbnbChicagoData`.

```R
> airbnbChicagoData$neighborhood
> airbnbChicagoData$reviews
```

One can also extract particular columns using the square brackets and the name of the column.

```R
> airbnbChicagoData["reviews"]
```
This also works by parsing a vector of multiple column names

```R
> airbnbChicagoData[c("reviews", "neighborhood")]
```
Notice how the resulting data frame also has the columns in the order that you specify in the vector?

## Useful functions with data frames
Some useful functions when looking at particular columns include `unique`, which gives all unique values within a column, and table which gives a count of each unique values within a column. These are EXTREMELY USEFUL. The `unique` function will also come in handy when you wish to iterate over subsets of your data. We will come back to that!

```R
unique(airbnbChicagoData$neighborhood)
table(airbnbChicagoData$neighborhood)
```

Since these columns are extracted as vectors, the usual operators work on them

```R
> mean(airbnbChicagoData$reviews)
> sum(airbnbChicagoData$reviews)
```

One can also order the rows by values in a column (or even multiple columns)
```R
> airbnbChicagoData[order(airbnbChicagoData$neighborhood),]
> airbnbChicagoData[rev(order(airbnbChicagoData$reviews)),]
> airbnbChicagoData[order(airbnbChicagoData$neighborhood, airbnbChicagoData$reviews),]
```

**EXERCISE**:

* Take a few minutes to explore the AirBnB dataset `airbnbChicagoData`.  How many variables does it contain?  What data types are each variable?  

* How many different neighborhoods are there?

* Sort dataset by the number of bedrooms, followed by price to the least seeds.

## Subsetting dataframes
Frequently you will find yourself wanting to perform operations on parts of dataframes rather than the whole thing. Thankfully, there are many different ways by which one may subset a data frame! They come in two main flavors: 1) produce a vector of indices, or 2) produce a `logical` vector. These vectors can then be used to target particular rows (or columns) of a dataframe.

I shall demonstrate the first strategy using the function `which`. Say I am only interested in AirBNB listings that have more than 4.5 stars, the `which` function gives a vector of indices that meet the condition specified.

```{R}
> which(airbnbChicagoData$overall_satisfaction >= 4.5)
```

To only get the rows, one can then simply use the vector output from the `which` function in a square bracket.

```{R}
> awesomeListings <- airbnbChicagoData[which(airbnbChicagoData$overall_satisfaction >= 4.5),]
```

One can even have multiple conditions using the `&` (AND) and `|` (OR) operators.

```{R}
> airbnbChicagoData[which(airbnbChicagoData$overall_satisfaction >= 4.5 & airbnbChicagoData$neighborhood ==  "Ravenswood"),]
```

If you prefer, one may even use set operators `setdiff`, `intersect` and `union` to create compound indices rather than use conditionals. This may be a useful strategy if you may want to explore different combinations of conditions or have so many conditions that the code is becoming unreadable

```{R}
> highSatisInd <- which(airbnbChicagoData$overall_satisfaction >= 4.5)
> ravenswoodInd <- which(airbnbChicagoData$neighborhood == "Ravenswood") 
> airbnbChicagoData[intersect(highSatisInd, ravenswoodInd),]
```

**EXERCISE**
* Using only single `which` function, subset the airbnb data to include only "Ravenswood" and "Wrigleyville" neighborhoods that have more than 3 reviews
* Subset the airbnb data in such a way that it only contains Ravenswood listings with more than 3 reviews and Wrigleyville listings with overall satisfaction of 5.

Coupled with negative indexing, one can choose instead to remove certain rows (rather than selecting the ones you want)

```{R}
> airbnbChicagoData[- which(airbnbChicagoData$overall_satisfaction < 4.5), ]
```

One can also combine both the column indexing with row indexing. Note how I no longer include a comma in my square bracket this is now operating on a vector (one-dimensional)
```{R}
> airbnbChicagoData$neighborhood[which(airbnbChicagoData$overall_satisfaction < 4.5)]
```

Alternatively, one may subset by row first, before extracting a column. In this case, the comma will be necessary!
```{R}
> airbnbChicagoData[which(airbnbChicagoData$overall_satisfaction < 4.5),]$neighborhood
```

However, one should be a little careful with conditionals in general, as NAs often don't work well with them. The safest strategy is to often to check every single stage first to ensure you are getting what you want! I took me years before I could code in R confidently enough, and with experience, you will hopefully start to preempt these errors and spend less time debugging. In this case, you may want to remove the NAs (see below).

```{R}
> airbnbChicagoData[- which(airbnbChicagoData$overall_satisfaction < 4.5), ]$overall_satisfaction
```

The second way to subset is to use logical vectors. These have the added advantage of being a little bit more readable, but with a small computational disadvantage (it turns out `which` works just a little faster, but will probably be negligible with small data sets).

```{R}
> airbnbChicagoData[airbnbChicagoData$overall_satisfaction < 4.5, ]
> airbnbChicagoData[airbnbChicagoData$overall_satisfaction < 4.5 |  airbnbChicagoData$neighborhood == "Ravenswood", ]
```

One really powerful function is the `%in%` function. It produces a vector of logicals; TRUE if something is inside the provided vector or FALSE if it is not. This is especially useful if you have multiple categorical values that you would like to subset with. No need to create an individual conditional test for each one!!!

```{R}
> testData <- airbnbChicagoData[airbnbChicagoData$neighborhood %in% c("Ravenswood", "Wrigleyville"), ]
> unique(testData$neighborhood)
```

The last way to subset a data frame is to use the `subset` function.

```R
> subset(airbnbChicagoData, overall_satisfaction == 5.0 & neighborhood %in% c("Ravenswood", "Wrigleyville"))
```
Notice that `overall_satisfaction` is not in quotes. This is because the subset function knows that to use only names within the data frame specified and not the larger workspace.

How does one invert logicals? 
```R
> subset(airbnbChicagoData, ! overall_satisfaction == 5.0)
```
**EXERCISE**
* Create a subset of the airbnb data that only includes private room listings with more than 3 reviews. Achieve this in two separate ways: 1) using the `subset` function and 2) conditional operators
* Achieve the above using only one `!`

## Factors and levels
Factors are a special class of vector, where the values represent categorical values. Some examples may include  treatments in an experimental study, or species in a comparative study.

In the case of the AirBnB data, `room_type`, `neighborhood` and `last_modified` were imported as factors. By default `read.table` and `read.csv` will interpret columns that contain any strings as factors. 

One can see the factor levels using the levels function
```{R}
levels(airbnbChicagoData$room_type)
```

Factors are in general a HUGE PAIN IN THE ASS, but once you understand how they work, they can be useful. Factors are basically a memory-saving technique. If you have a large data frame where categorical values (i.e., strings) are often repeated, it is saves a lot of memory to encode these values as integers (rather than strings of characters) and create a reference list that helps R interpret what these integers map back to.

```R
> library(pryr)
> airbnbChicagoData <- read.csv("~/Desktop/airbnb_chicago_2015-10-03.csv") # strings are by default interpreted as factors
> object_size(airbnbChicagoData)
> airbnbChicagoData <- read.csv("~/Desktop/airbnb_chicago_2015-10-03.csv", stringsAsFactors = FALSE)
> object_size(airbnbChicagoData)
```

This may give you a hint as to how they work

```{R}
> head(airbnbChicagoData$room_type)
> as.numeric(airbnbChicagoData$room_type)
> levels(airbnbChicagoData$room_type)
```

Because these reference mapping lists are initialized when the dataframe is first created, by subsetting the dataframe, these "reference lists" will still persist until it is rebuilt. this can create some oddities.

```R
> testData <- subset(airbnbChicagoData, room_type == "Entire home/apt")
> levels(testData$room_type)
> testData$room_type <- as.factor(as.vector(testData$room_type))
> levels(testData$room_type)
```

R also uses these factor levels to do plotting, and so factor levels can throw it off
```R
> boxplot(overall_satisfaction ~ neighborhood, airbnbChicagoData)
> boxplot(overall_satisfaction ~ neighborhood, subset(airbnbChicagoData, neighborhood %in% c("Albany Park", "Woodlawn")))
```

In this case, it might be easier to just change the factors into vectors
```{R}
> testData <- subset(airbnbChicagoData, neighborhood %in% c("Albany Park", "Woodlawn"))
> testData$neighborhood <-  as.vector(testData$neighborhood)
> boxplot(overall_satisfaction ~ neighborhood, data = testData))
```

## Removing NAs

Sometimes you may encounter missing values in dataframes.  These are abbreviated NA and they can be a real pain.  Sometimes they might represent values that simply were not collected or calculated and sometimes they might represent errors in data reading, coercing, or calculation.  An example:

```R
> is.na(airbnbChicagoData$room_type)
> sum(is.na(airbnbChicagoData$room_type)
> airbnbChicagoData[! is.na(airbnbChicagoData$room_type),]

> ?na.omit
```

## Merging Data frames
What if one would like to combine data from multiple data frames? Here is some code courtesy of the following link which I will use for demonstration purposes (https://stackoverflow.com/questions/1299871/how-to-join-merge-data-frames-inner-outer-left-right).

```{R}
df1 = data.frame(CustomerId = c(1:6), Product = c(rep("Toaster", 3), rep("Radio", 3)))
df2 = data.frame(CustomerId = c(2, 4, 6), State = c(rep("Alabama", 2), rep("Ohio", 1)))

merge(x = df1, y = df2, by = "CustomerId")
merge(x = df1, y = df2, by = "CustomerId", all.x = TRUE)
?merge
```

**EXERCISE**
As a complement to the AirBnB pricing dataset, we have additional socioeconomic data for various neighborhoods in Chicago provided by the state, and we would like to integrate that into our dataset (https://data.cityofchicago.org/Health-Human-Services/Selected-socioeconomic-indicators-by-neighborhood/i9hv-en6g/data)
The data can be downloaded through the following link [.csv file](https://raw.githubusercontent.com/ibgradR/Rworkshop_2018/master/datasets/chicagoEconomicIndicators.csv)
* How many of the neighborhoods in the socioeconomic dataset are in the airbnb dataset
* Merge the two datasets using the `merge` function

## Data pipelines
![](https://upload.wikimedia.org/wikipedia/en/b/b9/MagrittePipe.jpg)
* Never edit your raw data frame directly; export intermediates or analysis-ready cleaned up data (e.g., `write.csv`, `saveRDS`)
* For complex data, instead of using an unwieldly spreadsheet that contains everything, it can be useful to save compartmentalized bits of information in separate spreadsheets and bring them together programmatically in R
* Try to create separate variables (with meaningful variable names) for intermediate data frames
* You can also export these intermediates with `write.csv` or `saveRDS`
* Given above, it might be useful to organize your files into subfolders, and write code that connects between them
  * `raw` / `data`
  * `source` / `code`
  * `results`
  * `figures`