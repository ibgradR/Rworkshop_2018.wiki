The ["tidyverse"](https://www.tidyverse.org/) is a set of relatively new R packages designed to streamline data analysis. You can do most of what the tidyverse does in base R, but these packages do things in a way that designed to be aesthetically cleaner, more expressive, and computationally more efficient. The tidyverse is (arguably) what the future of R looks like, and many courses are starting to teach it to R newbies from day one. It looks and feels a bit different from the R we've learned so far, but if you stick with it you'll find it's both powerful and beautiful.

Technically the tidyverse includes dozens of R packages, but six comprise the core tidyverse: `ggplot2`, `dplyr`, `tidyr`, `readr`, `purr`, and `tibble`. This tutorial will cover `tibble`, `dplyr`, and `tidyr`; today's other tutorial is focused on `ggplot2`.

In brief, `dplyr` and `tidyr` provide a set of functions that make changes to data frames. This tutorial will cover the following key functions:

Helpers:

* `tibble`, a variant of the data frame.
* the pipe, a handy way to cleanly manage workflows.

Modify tables (`dplyr`):

* `mutate()` adds or modifies a column.
* `select()` subsets columns by name.
* `filter()` subsets rows based on logical conditions.
* `group_by()` partitions a data frame into groups for further analysis.
* `summarize()` calculates statistics across multiple rows.
* `arrange()` sorts by column values.
* `do()` performs any arbitrary operation on a grouped dataset.

Join tables (`dplyr`):

* `full_join()` merges all records from two tables.
* `left_join()` merges one table with relevant records from a second table.

Reorganize tables (`tidyr`):

* `gather()` collapses multiple columns into a pair of key-value variables.
* `spread()` expands a key-value variables into multiple columns.
* `unite()` merges columns.
* `separate()` splits columns.


Be sure to install and load the `tidyverse` library. You could install and load the constituent libraries individually, but `tidyverse` does them all at once.

```{R, message=F}
install.packages("tidyverse")
library(tidyverse)
```

You may find it helpful to check out the cheatsheets from RStudio on these topics, [here](https://github.com/rstudio/cheatsheets/raw/master/data-transformation.pdf) and [here](https://github.com/rstudio/cheatsheets/raw/master/data-import.pdf), for more details, related functions, and future reference. 

<br>
<br>

## tibble

All the `tibble` package does is provide an ever-so-slightly different version of data frames. For our purposes the main difference is that when you print a `tibble` to the console, it prints a tidy subset of the table that fits on the screen, rather than the entire sprawling behemoth. `tidyverse` functions accept either data frames or tibbles as inputs but return tibbles as outputs. You can ignore the distinction -- for most intents and purposes tibbles work just like data frames, both inside and outside the tidyverse.

<br>

## The pipe

Before we get into the meat of the tidyverse functions, let's meet the pipe: `%>%`

The pipe lets you link function calls together, automatically inserting the result of one expression into the first argument of the next function. These examples show standard and piped versions of some super basic functions:

```{R}
sqrt(10)
10 %>% sqrt()

x <- c(2, 7, 4)
x <- 2 %>% c(7, 4)
```

What if you want to pipe something into an argument that is not the first argument of the function? No problem, just insert a dot where you want the piped expression to go:

```{R}
10 %>% rnorm(n = 5, mean = ., sd = 1)
```

This may all seem inane in such a simple context, but in an analysis that involves a bunch of consecutive operations, it can help make your code way shorter and more intuitive. Let's say we wanted to simulate a vector of numbers, square them, remove NA values, rescale the values, and then take the mean. Here's a way to do that in base R:

```{R}
my_simulated_data_set <- seq(0, 100, 5)
my_simulated_data_set <- c(my_simulated_data_set, NA)
my_simulated_data_set <- sample(my_simulated_data_set, 30, replace=T)
my_simulated_data_set <- sqrt(my_simulated_data_set)
my_simulated_data_set <- na.omit(my_simulated_data_set)
my_simulated_data_set <- scale(my_simulated_data_set, center=F, scale=T)
mean(my_simulated_data_set)
```

But dang, having to write `my_simulated_data_set` and `<-` over and over sure wasted a lot of time and detracted from the readability of the code. It was also computationally inefficient to save a bunch of intermediate variables. We could shorten things up with nested function calls, but then it's even harder to see what's going on, because the function names aren't in order and they're separated from their arguments:

```{R}
mean(scale(na.omit(sqrt(sample(c(seq(0, 100, 5), NA), 30, replace=T))), center=F, scale=T), na.rm=T)
```

Now let's try it with the pipe. Shorter and less cluttered than the first way, and much more readable than the second way: 

```{R}
seq(0, 100, 5) %>%
      c(NA) %>%
      sample(30, replace=T) %>%
      sqrt() %>%
      na.omit() %>%
      scale(center=F, scale=T) %>%
      mean(na.rm=T)
```

Every one of the `tidyverse` functions we'll cover takes a data frame as it's first argument, and also returns a data frame. Because of this, we can almost always link them together with a pipe, making our code cleaner to read and write.

Lastly, what about binary operators -- can you use the pipe with functions like `+` or `==`? Yes indeed. Any binary operator can actually be rewritten like a traditional function call using parentheses, by using the quoted name of the function. So for example we can write `2 + 3` as `"+"(2, 3)`. This format lends itself nicely to the pipe. 

> **EXERCISE:** Rewrite the following code using pipes:
> ```{R}
> x <- runif(10000, 0, 100)
> x <- x ^ 2
> hist(x)
> ```



<br>

## Modifying data

We'll use the built-in dataset called `storms` for this tutorial.


### mutate()

`mutate` adds or modifies a variable, and returns the modified data frame. If the only variables you care about moving forward are the new ones you've just created with `mutate`, you can instead use the `transmute` function, which drops all the other variables, returning a table with just the newly defined ones.

The `mutate` function takes 2+ arguments: a dataset, and one or more expressions creating new variables. The syntax is simple, as if all variables were in the global environment rather than part of a data frame -- no quotes, brackets, or dollar signs, just the bare variable names and an equals sign.

```{R}
# mutate(storms, force = wind ^ 3)
storms %>%
      mutate(force = wind ^ 3)

# A tibble: 10,010 x 14
    name  year month   day  hour   lat  long              status category  wind pressure ts_diameter hu_diameter force
   <chr> <dbl> <dbl> <int> <dbl> <dbl> <dbl>               <chr>    <ord> <int>    <int>       <dbl>       <dbl> <dbl>
 1   Amy  1975     6    27     0  27.5 -79.0 tropical depression       -1    25     1013          NA          NA 15625
 2   Amy  1975     6    27     6  28.5 -79.0 tropical depression       -1    25     1013          NA          NA 15625
 3   Amy  1975     6    27    12  29.5 -79.0 tropical depression       -1    25     1013          NA          NA 15625
 4   Amy  1975     6    27    18  30.5 -79.0 tropical depression       -1    25     1013          NA          NA 15625
 5   Amy  1975     6    28     0  31.5 -78.8 tropical depression       -1    25     1012          NA          NA 15625
 6   Amy  1975     6    28     6  32.4 -78.7 tropical depression       -1    25     1012          NA          NA 15625
 7   Amy  1975     6    28    12  33.3 -78.0 tropical depression       -1    25     1011          NA          NA 15625
 8   Amy  1975     6    28    18  34.0 -77.0 tropical depression       -1    30     1006          NA          NA 27000
 9   Amy  1975     6    29     0  34.4 -75.8      tropical storm        0    35     1004          NA          NA 42875
10   Amy  1975     6    29     6  34.0 -74.8      tropical storm        0    40     1002          NA          NA 64000
# ... with 10,000 more rows
```

```{R}
storms %>%
      mutate(wind = wind / 1.15078,
             long = ifelse(long<0, 360+long, long))

# A tibble: 10,010 x 13
    name  year month   day  hour   lat  long              status category     wind pressure ts_diameter hu_diameter
   <chr> <dbl> <dbl> <int> <dbl> <dbl> <dbl>               <chr>    <ord>    <dbl>    <int>       <dbl>       <dbl>
 1   Amy  1975     6    27     0  27.5 281.0 tropical depression       -1 21.72440     1013          NA          NA
 2   Amy  1975     6    27     6  28.5 281.0 tropical depression       -1 21.72440     1013          NA          NA
 3   Amy  1975     6    27    12  29.5 281.0 tropical depression       -1 21.72440     1013          NA          NA
 4   Amy  1975     6    27    18  30.5 281.0 tropical depression       -1 21.72440     1013          NA          NA
 5   Amy  1975     6    28     0  31.5 281.2 tropical depression       -1 21.72440     1012          NA          NA
 6   Amy  1975     6    28     6  32.4 281.3 tropical depression       -1 21.72440     1012          NA          NA
 7   Amy  1975     6    28    12  33.3 282.0 tropical depression       -1 21.72440     1011          NA          NA
 8   Amy  1975     6    28    18  34.0 283.0 tropical depression       -1 26.06927     1006          NA          NA
 9   Amy  1975     6    29     0  34.4 284.2      tropical storm        0 30.41415     1004          NA          NA
10   Amy  1975     6    29     6  34.0 285.2      tropical storm        0 34.75903     1002          NA          NA
# ... with 10,000 more rows
```

> **Exercise:** use `mutate` to create a new variable in the storms dataset, representing the *area* covered by hurricane-force winds, from the `hu_diameter` variable. Do the same for the area covered by tropical storm-force winds, from the `ts_diameter` variable. Finally, create a third new variable that's the ratio of these two areas.

***

### select()

The `select` function lets you pick (or drop) variables by name. As always, the first argument is a data frame, so we can pipe our `storms` data straight in. And again, we use bare variable names. We can list individual columns to keep, we can select sequences of columns using `:`, or we can select columns to drop using a `-` symbol:

```{R}
storms %>%
      select(year, lat, long)

# A tibble: 10,010 x 3
    year   lat  long
   <dbl> <dbl> <dbl>
 1  1975  27.5 -79.0
 2  1975  28.5 -79.0
 3  1975  29.5 -79.0
 4  1975  30.5 -79.0
 5  1975  31.5 -78.8
 6  1975  32.4 -78.7
 7  1975  33.3 -78.0
 8  1975  34.0 -77.0
 9  1975  34.4 -75.8
10  1975  34.0 -74.8
# ... with 10,000 more rows
```

```{R}
storms %>%
      select(year:day, wind)

# A tibble: 10,010 x 4
    year month   day  wind
   <dbl> <dbl> <int> <int>
 1  1975     6    27    25
 2  1975     6    27    25
 3  1975     6    27    25
 4  1975     6    27    25
 5  1975     6    28    25
 6  1975     6    28    25
 7  1975     6    28    25
 8  1975     6    28    30
 9  1975     6    29    35
10  1975     6    29    40
# ... with 10,000 more rows
```

```{R}
storms %>%
      select(-name, -status)

# A tibble: 10,010 x 11
    year month   day  hour   lat  long category  wind pressure ts_diameter hu_diameter
   <dbl> <dbl> <int> <dbl> <dbl> <dbl>    <ord> <int>    <int>       <dbl>       <dbl>
 1  1975     6    27     0  27.5 -79.0       -1    25     1013          NA          NA
 2  1975     6    27     6  28.5 -79.0       -1    25     1013          NA          NA
 3  1975     6    27    12  29.5 -79.0       -1    25     1013          NA          NA
 4  1975     6    27    18  30.5 -79.0       -1    25     1013          NA          NA
 5  1975     6    28     0  31.5 -78.8       -1    25     1012          NA          NA
 6  1975     6    28     6  32.4 -78.7       -1    25     1012          NA          NA
 7  1975     6    28    12  33.3 -78.0       -1    25     1011          NA          NA
 8  1975     6    28    18  34.0 -77.0       -1    30     1006          NA          NA
 9  1975     6    29     0  34.4 -75.8        0    35     1004          NA          NA
10  1975     6    29     6  34.0 -74.8        0    40     1002          NA          NA
# ... with 10,000 more rows
```

There are several helper functions that work with `select` to make it easier to specify multiple columns:
* `contains()` selects columns whose names contain a particular pattern of letters.
* `starts_with()` and `ends_with()` selects columns whose names begin or end with a particular pattern.

```{R}
storms %>%
      select(contains("diameter"))

# A tibble: 10,010 x 2
   ts_diameter hu_diameter
         <dbl>       <dbl>
 1          NA          NA
 2          NA          NA
 3          NA          NA
 4          NA          NA
 5          NA          NA
 6          NA          NA
 7          NA          NA
 8          NA          NA
 9          NA          NA
10          NA          NA
# ... with 10,000 more rows
```
> **EXERCISE:** Using the `iris` dataset, select both the `Species` column and all columns that end with `Width`. Then get the same result in a different way, instead dropping the `Sepal.Length` and `Petal.Length` columns.


***

### rename()

`rename` changes the names of columns in your data. Just type the new name, equals, and the old name. Separate multiple renaming operations with commas. 

```{R}
storms %>%
      select(lat, long, pressure, wind) %>%
      rename(latitude = lat,
             longitude = long)

# A tibble: 10,010 x 4
   latitude longitude pressure  wind
      <dbl>     <dbl>    <int> <int>
 1     27.5     -79.0     1013    25
 2     28.5     -79.0     1013    25
 3     29.5     -79.0     1013    25
 4     30.5     -79.0     1013    25
 5     31.5     -78.8     1012    25
 6     32.4     -78.7     1012    25
 7     33.3     -78.0     1011    25
 8     34.0     -77.0     1006    30
 9     34.4     -75.8     1004    35
10     34.0     -74.8     1002    40
# ... with 10,000 more rows
```
***


### filter()

`filter` subsets rows by value. It's the tidyverse alternative to indexing data frames using brackets. It takes a set of logical expressions operating on bare variable names. To filter on multiple conditions, these expressions can be separated by commas rather than the `&` operator.

```{R}
# storms[storms$name=="Sandy",]
storms %>%
      filter(name=="Sandy")

# A tibble: 33 x 13
    name  year month   day  hour   lat  long              status category  wind pressure ts_diameter hu_diameter
   <chr> <dbl> <dbl> <int> <dbl> <dbl> <dbl>               <chr>    <ord> <int>    <int>       <dbl>       <dbl>
 1 Sandy  2012    10    22    12  13.1 -78.6 tropical depression       -1    30     1002      0.0000      0.0000
 2 Sandy  2012    10    22    18  12.7 -78.7      tropical storm        0    35     1000     69.0468      0.0000
 3 Sandy  2012    10    23     0  12.6 -78.4      tropical storm        0    40      998     69.0468      0.0000
 4 Sandy  2012    10    23     6  12.9 -78.1      tropical storm        0    40      998     92.0624      0.0000
 5 Sandy  2012    10    23    12  13.4 -77.9      tropical storm        0    40      995    115.0780      0.0000
 6 Sandy  2012    10    23    18  14.0 -77.6      tropical storm        0    45      993    138.0936      0.0000
 7 Sandy  2012    10    24     0  14.7 -77.3      tropical storm        0    55      990    218.6482      0.0000
 8 Sandy  2012    10    24     6  15.6 -77.1      tropical storm        0    60      987    230.1560      0.0000
 9 Sandy  2012    10    24    12  16.6 -76.9           hurricane        1    65      981    264.6794     23.0156
10 Sandy  2012    10    24    18  17.7 -76.7           hurricane        1    75      972    287.6950     63.2929
# ... with 23 more rows
```

```{R}
# storms[storms$status=="hurricane" & storms$month<7,]
storms %>%
      filter(status=="hurricane", month<7)

# A tibble: 18 x 13
      name  year month   day  hour   lat  long    status category  wind pressure ts_diameter hu_diameter
     <chr> <dbl> <dbl> <int> <dbl> <dbl> <dbl>     <chr>    <ord> <int>    <int>       <dbl>       <dbl>
 1 Alberto  1982     6     3    18  24.0 -83.6 hurricane        1    75      985          NA          NA
 2 Alberto  1982     6     4     0  24.8 -83.4 hurricane        1    65      992          NA          NA
 3  Bonnie  1986     6    25    18  27.7 -92.2 hurricane        1    65     1001          NA          NA
 4  Bonnie  1986     6    26     0  28.2 -92.9 hurricane        1    70      999          NA          NA
 5  Bonnie  1986     6    26     6  29.0 -93.7 hurricane        1    75      995          NA          NA
 6  Bonnie  1986     6    26    10  29.6 -94.2 hurricane        1    75      990          NA          NA
 7  Bonnie  1986     6    26    12  29.9 -94.3 hurricane        1    65      992          NA          NA
 8 Allison  1995     6     4    12  24.7 -86.2 hurricane        1    65      987          NA          NA
 9 Allison  1995     6     4    18  26.2 -86.2 hurricane        1    65      988          NA          NA
10 Allison  1995     6     5     0  27.6 -86.1 hurricane        1    65      988          NA          NA
11    Alex  2010     6    30     0  23.0 -94.4 hurricane        1    65      973    322.2184     34.5234
12    Alex  2010     6    30     6  23.1 -94.8 hurricane        1    70      966    322.2184     40.2773
13    Alex  2010     6    30    12  23.5 -95.2 hurricane        1    75      958    322.2184     74.8007
14    Alex  2010     6    30    15  24.0 -95.5 hurricane        1    75      958    322.2184     74.8007
15    Alex  2010     6    30    18  24.3 -96.2 hurricane        1    80      962    356.7418     74.8007
16   Chris  2012     6    21     6  39.5 -45.5 hurricane        1    70      982    138.0936     28.7695
17   Chris  2012     6    21    12  40.5 -43.9 hurricane        1    75      974    149.6014     34.5234
18   Chris  2012     6    21    18  41.9 -42.9 hurricane        1    70      975    149.6014     28.7695
```
***

### arrange()

`arrange` sorts rows based on values in one or more columns, with column names separated by columns. Pretty straightforward. To arrange in descending order, simply wrap the variable name in `desc()`.

```{R}
storms %>%
      arrange(name, pressure)

# A tibble: 10,010 x 13
       name  year month   day  hour   lat  long              status category  wind pressure ts_diameter hu_diameter
      <chr> <dbl> <dbl> <int> <dbl> <dbl> <dbl>               <chr>    <ord> <int>    <int>       <dbl>       <dbl>
 1 AL011993  1993     6     1    12  25.4 -77.5 tropical depression       -1    30      999          NA          NA
 2 AL011993  1993     6     1    18  26.1 -75.8 tropical depression       -1    30      999          NA          NA
 3 AL011993  1993     6     2     0  26.7 -74.0 tropical depression       -1    30      999          NA          NA
 4 AL011993  1993     6     2     6  27.8 -71.8 tropical depression       -1    30      999          NA          NA
 5 AL011993  1993     6     1     0  23.2 -80.3 tropical depression       -1    25     1000          NA          NA
 6 AL011993  1993     6     1     6  24.5 -79.0 tropical depression       -1    25     1000          NA          NA
 7 AL011993  1993     5    31    18  22.3 -82.0 tropical depression       -1    25     1002          NA          NA
 8 AL011993  1993     5    31    12  21.5 -84.0 tropical depression       -1    25     1003          NA          NA
 9 AL012000  2000     6     7    18  21.0 -93.0 tropical depression       -1    25     1008          NA          NA
10 AL012000  2000     6     8     0  20.9 -92.8 tropical depression       -1    25     1009          NA          NA
# ... with 10,000 more rows
```

```{R}
storms %>%
      arrange(desc(wind))

# A tibble: 10,010 x 13
      name  year month   day  hour   lat  long    status category  wind pressure ts_diameter hu_diameter
     <chr> <dbl> <dbl> <int> <dbl> <dbl> <dbl>     <chr>    <ord> <int>    <int>       <dbl>       <dbl>
 1 Gilbert  1988     9    14     0  19.7 -83.8 hurricane        5   160      888          NA          NA
 2   Wilma  2005    10    19    12  17.3 -82.8 hurricane        5   160      882    304.9567     74.8007
 3 Gilbert  1988     9    14     6  19.9 -85.3 hurricane        5   155      889          NA          NA
 4   Mitch  1998    10    26    18  16.9 -83.1 hurricane        5   155      905          NA          NA
 5   Mitch  1998    10    27     0  17.2 -83.8 hurricane        5   155      910          NA          NA
 6    Rita  2005     9    22     3  24.7 -87.3 hurricane        5   155      895          NA          NA
 7    Rita  2005     9    22     6  24.8 -87.6 hurricane        5   155      897    345.2340    126.5858
 8   Anita  1977     9     2     6  24.2 -97.1 hurricane        5   150      926          NA          NA
 9   David  1979     8    30    18  16.6 -66.2 hurricane        5   150      924          NA          NA
10   David  1979     8    31    18  17.9 -69.7 hurricane        5   150      926          NA          NA
# ... with 10,000 more rows
```
> **EXERCISE:** Filter the `storms` dataset to include only observations of hurricane "Katrina" that are category 2 or greater, and then arrange them in descending order of wind speed. 

***

### group_by()

Many analyses require performing the same operation on many subsets of your data. `dplyr` makes this easy with the `group_by` function, which creates a "grouped" table -- essentially, the original table is partitioned into multiple smaller tables based on the value of one or more variables. When we then operate on the grouped table (e.g. using `mutate` or `filter` in the two examples below) the operation is applied individually within each group rather than on the entire dataset.

```{R}
storms %>%
      group_by(name) %>%
      mutate(wind_norm = wind / max(wind),
             pressure = ecdf(pressure)(pressure))

# A tibble: 10,010 x 14
# Groups:   name [198]
    name  year month   day  hour   lat  long              status category  wind  pressure ts_diameter hu_diameter wind_norm
   <chr> <dbl> <dbl> <int> <dbl> <dbl> <dbl>               <chr>    <ord> <int>     <dbl>       <dbl>       <dbl>     <dbl>
 1   Amy  1975     6    27     0  27.5 -79.0 tropical depression       -1    25 1.0000000          NA          NA 0.4166667
 2   Amy  1975     6    27     6  28.5 -79.0 tropical depression       -1    25 1.0000000          NA          NA 0.4166667
 3   Amy  1975     6    27    12  29.5 -79.0 tropical depression       -1    25 1.0000000          NA          NA 0.4166667
 4   Amy  1975     6    27    18  30.5 -79.0 tropical depression       -1    25 1.0000000          NA          NA 0.4166667
 5   Amy  1975     6    28     0  31.5 -78.8 tropical depression       -1    25 0.8666667          NA          NA 0.4166667
 6   Amy  1975     6    28     6  32.4 -78.7 tropical depression       -1    25 0.8666667          NA          NA 0.4166667
 7   Amy  1975     6    28    12  33.3 -78.0 tropical depression       -1    25 0.8000000          NA          NA 0.4166667
 8   Amy  1975     6    28    18  34.0 -77.0 tropical depression       -1    30 0.7666667          NA          NA 0.5000000
 9   Amy  1975     6    29     0  34.4 -75.8      tropical storm        0    35 0.7333333          NA          NA 0.5833333
10   Amy  1975     6    29     6  34.0 -74.8      tropical storm        0    40 0.7000000          NA          NA 0.6666667
# ... with 10,000 more rows
```

```{R}
storms %>%
      group_by(year, status) %>%
      filter(wind == max(wind, na.rm=T))

# A tibble: 2,087 x 13
# Groups:   year, status [123]
    name  year month   day  hour   lat  long              status category  wind pressure ts_diameter hu_diameter
   <chr> <dbl> <dbl> <int> <dbl> <dbl> <dbl>               <chr>    <ord> <int>    <int>       <dbl>       <dbl>
 1   Amy  1975     6    28    18  34.0 -77.0 tropical depression       -1    30     1006          NA          NA
 2   Amy  1975     6    30    12  35.9 -70.5      tropical storm        0    60      987          NA          NA
 3   Amy  1975     6    30    18  36.2 -70.2      tropical storm        0    60      987          NA          NA
 4   Amy  1975     7     1     0  36.2 -69.8      tropical storm        0    60      984          NA          NA
 5   Amy  1975     7     1     6  36.2 -69.4      tropical storm        0    60      984          NA          NA
 6   Amy  1975     7     1    12  36.2 -68.3      tropical storm        0    60      984          NA          NA
 7   Amy  1975     7     1    18  36.7 -67.2      tropical storm        0    60      984          NA          NA
 8   Amy  1975     7     2     0  37.4 -66.7      tropical storm        0    60      984          NA          NA
 9   Amy  1975     7     2     6  37.3 -65.9      tropical storm        0    60      984          NA          NA
10   Amy  1975     7     2    12  37.3 -65.1      tropical storm        0    60      981          NA          NA
# ... with 2,077 more rows
```

***

### summarize()

`summarize` is used to calculate summary statistics across multiple rows, generally after using `group_by`. It returns a data frame with one row for every group, and one column for every grouping variable plus each newly defined summary variable. The syntax is similar to `mutate`, except that the expressions should return a single value rather than a vector of values.

```{R}
storms %>%
      summarize(wind = mean(wind))

# A tibble: 1 x 1
    wind
   <dbl>
1 53.495
```

```{R}
storms %>%
      group_by(status) %>%
      summarize(wind_avg = mean(wind),
                wind_max = max(wind))

# A tibble: 3 x 3
               status wind_avg wind_max
                <chr>    <dbl>    <dbl>
1           hurricane 85.96894      160
2 tropical depression 27.26916       30
3      tropical storm 45.80590       70
```

```{R}
storms %>%
      group_by(year, month) %>%
      summarize(n_records = n(),
                n_storms = length(unique(name)),
                records_per_storm = n_records / n_storms)

# A tibble: 198 x 5
# Groups:   year [?]
    year month n_records n_storms records_per_storm
   <dbl> <dbl>     <int>    <int>             <dbl>
 1  1975     6        16        1                16
 2  1975     7        14        1                14
 3  1975     8        40        2                20
 4  1975     9        16        2                 8
 5  1976     8        18        1                18
 6  1976     9        18        1                18
 7  1976    10        16        1                16
 8  1977     8        10        1                10
 9  1977     9        34        2                17
10  1977    10         9        1                 9
# ... with 188 more rows
```

> **EXERCISE:** With the `storms` dataset, use `group_by` and `summarize` twice each to make a table listing the name of the longest-lasting storm (the one with the most records) in each year.


***

### multi-column operations

So far we've seen how to use `mutate` and `summarize` to operate on one column at a time. But often, we might want to apply the same function to many columns at once -- say, if we wanted to scale several variables, or take the mean of each of variable. To do this, `dplyr` offers us the `mutate_all()`, `mutate_if()`, and `mutate_at()` functions, as well as corresponding versions of `summarize`.

E.g. to rescale several variables at once using `mutate_at`:

```{R}
storms %>%
      select(name, wind, pressure) %>%
      mutate_at(vars(wind, pressure), scale)

# A tibble: 10,010 x 3
    name       wind  pressure
   <chr>      <dbl>     <dbl>
 1   Amy -1.0870203 1.0688773
 2   Amy -1.0870203 1.0688773
 3   Amy -1.0870203 1.0688773
 4   Amy -1.0870203 1.0688773
 5   Amy -1.0870203 1.0176393
 6   Amy -1.0870203 1.0176393
 7   Amy -1.0870203 0.9664014
 8   Amy -0.8962816 0.7102115
 9   Amy -0.7055428 0.6077356
10   Amy -0.5148041 0.5052596
# ... with 10,000 more rows
```

Or to take the average and max of all variables in the `iris` dataset, for each species:

```{R}
iris %>%
      group_by(Species) %>%
      summarize_all(funs(mean, max)) %>%
      str()

Classes ‘tbl_df’, ‘tbl’ and 'data.frame':	3 obs. of  9 variables:
 $ Species          : Factor w/ 3 levels "setosa","versicolor",..: 1 2 3
 $ Sepal.Length_mean: num  5.01 5.94 6.59
 $ Sepal.Width_mean : num  3.43 2.77 2.97
 $ Petal.Length_mean: num  1.46 4.26 5.55
 $ Petal.Width_mean : num  0.246 1.326 2.026
 $ Sepal.Length_max : num  5.8 7 7.9
 $ Sepal.Width_max  : num  4.4 3.4 3.8
 $ Petal.Length_max : num  1.9 5.1 6.9
 $ Petal.Width_max  : num  0.6 1.8 2.5
```

> **EXERCISE:** Make a table of the [minimum, median, and maximum] of [`wind` and `pressure`] (6 new variables total) for every unique combination of `month` and `status` in the `storms` dataset.


***

### do()

So there's a lot of stuff we've learned so far that you can do on grouped data frames with `dplyr`: mutating, summarizing, filtering, arranging, sampling. But if you want to do something not covered by one of these included functions, `dplyr` still has you covered -- you can use the `do()` function do perform arbitrary operations on each group of a grouped data frame. The most common use case is to run a statistical test, like `lm()` or `t.test()` for each group.

Let's say we wanted to fit a linear model on each storm in the `storms` dataset, with wind speed as a function of pressure. If we wrap an expression in `do()` that works on a data frame, it will be evaluated on each group of a grouped dataset. We have two choices for how to format the output: write a named expression that will be returned as a list, or write an expression that returns a data frame. 

Here's an example of the first way -- the output isn't much to look at, but each row of the `fit` variable is a linear model object that we could later extract and process.

```{R}
storms %>%
      group_by(name) %>%
      do(fit = lm(wind ~ pressure, data = .))

# A tibble: 198 x 2
       name      fit
 *    <chr>   <list>
 1 AL011993 <S3: lm>
 2 AL012000 <S3: lm>
 3 AL021992 <S3: lm>
 4 AL021994 <S3: lm>
 5 AL021999 <S3: lm>
 6 AL022000 <S3: lm>
 7 AL022001 <S3: lm>
 8 AL022003 <S3: lm>
 9 AL022006 <S3: lm>
10 AL031987 <S3: lm>
# ... with 188 more rows
```

Here are two ways to execute the second approach. One returns a data frame of each model's slope, while the other uses the `tidy` function from the `broom` package to convert the linear model into a data frame that includes a bunch of statistics.

```{R}
storms %>%
      group_by(name) %>%
      do(data.frame(slope = lm(wind ~ pressure, data = .)$coefficients[2])) %>%
      arrange(desc(name))

# A tibble: 198 x 2
# Groups:   name [198]
    name      slope
   <chr>      <dbl>
 1  Zeta -1.6802775
 2 Wilma -1.0536244
 3 Vince -2.4756335
 4   Two  0.2127660
 5  Tony -2.2093023
 6 Tomas -2.0837490
 7   Ten -0.2764423
 8 Tanya -1.2124134
 9 Tammy -4.4418605
10  Stan -1.4790519
# ... with 188 more rows
```

```{R}
library(broom)
storms %>%
      group_by(name) %>%
      do(tidy(lm(wind ~ pressure, data = .))) %>%
      arrange(desc(name))

# A tibble: 394 x 6
# Groups:   name [198]
    name        term    estimate   std.error  statistic      p.value
   <chr>       <chr>       <dbl>       <dbl>      <dbl>        <dbl>
 1  Zeta (Intercept) 1725.276168  48.3725880  35.666402 1.655303e-25
 2  Zeta    pressure   -1.680277   0.0483767 -34.733200 3.510792e-25
 3 Wilma (Intercept) 1097.281046  46.3471012  23.675290 6.479305e-26
 4 Wilma    pressure   -1.053624   0.0485409 -21.705911 1.899164e-24
 5 Vince (Intercept) 2509.968811 258.3990010   9.713539 1.054070e-05
 6 Vince    pressure   -2.475634   0.2593032  -9.547253 1.198306e-05
 7   Two (Intercept) -185.489362 153.5014674  -1.208388 2.484201e-01
 8   Two    pressure    0.212766   0.1520312   1.399489 1.850738e-01
 9  Tony (Intercept) 2252.596899 336.6769667   6.690677 5.427112e-05
10  Tony    pressure   -2.209302   0.3356688  -6.581793 6.218823e-05
# ... with 384 more rows
```

> **EXERCISE:** Using the `iris` dataset, create a new variable representing the difference between each sample's `Petal.Width` and the overall mean of that variable, and then group the dataset by `Species` and use `do()` to perform a `t.test()` for each species to get a p-value indicating whether it has petal widths significantly different from the mean.

***

<br>

## Database joins

Many data analyses involve merging information from multiple data tables that have some variables in common. For instance, we might want to merge the following two tables, in order to create a dataset linking bands with instruments:

```{R}
band_members

# A tibble: 3 x 2
   name    band
  <chr>   <chr>
1  Mick  Stones
2  John Beatles
3  Paul Beatles
```

```{R}
band_instruments

# A tibble: 3 x 2
   name  plays
  <chr>  <chr>
1  John guitar
2  Paul   bass
3 Keith guitar
```

The `dplyr` package has a set of `join` functions that combine tables in different ways. The most important is `full_join`, which returns a merged table that contains all the original data from both input tables. In this case both tables have a band member variable called "name" -- `full_join` will notice this, assume that these variables go together, and join the tables based on the values in that shared column:

```{R}
full_join(band_members, band_instruments)

Joining, by = "name"
# A tibble: 4 x 3
   name    band  plays
  <chr>   <chr>  <chr>
1  Mick  Stones   <NA>
2  John Beatles guitar
3  Paul Beatles   bass
4 Keith    <NA> guitar
```

What if the variables that go together have different names in the two tables? That would be the case for example in this version of the instruments dataset, in which the `name` variable is instead called `artist`:

```{R}
band_instruments2

# A tibble: 3 x 2
  artist  plays
   <chr>  <chr>
1   John guitar
2   Paul   bass
3  Keith guitar
```

In that case, we just have to manually tell the function which variables go together, using the `by` argument:

```{R}
full_join(band_members, band_instruments2, by=c("name" = "artist"))
```

Other types of join include `left_join`, `right_join`, `inner_join`, `semi_join`, and `anti_join`. Each of these keeps a different subset of the rows returned by full join. For example, if we don't care about instruments played by artists that aren't in our `band_members` dataset, we can use a `left_join` operation, which ignores rows in the second table that don't match the first table:

```{R}
left_join(band_members, band_instruments)

Joining, by = "name"
# A tibble: 3 x 3
   name    band  plays
  <chr>   <chr>  <chr>
1  Mick  Stones   <NA>
2  John Beatles guitar
3  Paul Beatles   bass
```

> **EXERCISE:** join the `band_members` dataset to the `babynames` dataset, to create a dataset charting the popularity of these three names over time. First you'll need to `install.pacakges("babynames"); library(babynames)`.





<br>

## Reshaping data

The `dplyr` verbs we've learned all modify the underlying data in a given table. The `tidyr` packages provides  functions that instead change how the data are organized. 

Multivariate data tables can be organized in "long" or "wide" formats, and often in various in-between formats. These are relative terms, with "long" data having more rows and fewer columns than "wide" data.  Consider the built-in `iris` dataset. Here's it's native format (ignoring that I converted it to a tibble, and added a unique sample ID column):

```{R, echo=F}
# A tibble: 150 x 6
   Sepal.Length Sepal.Width Petal.Length Petal.Width Species    ID
          <dbl>       <dbl>        <dbl>       <dbl>  <fctr> <int>
 1          5.1         3.5          1.4         0.2  setosa     1
 2          4.9         3.0          1.4         0.2  setosa     2
 3          4.7         3.2          1.3         0.2  setosa     3
 4          4.6         3.1          1.5         0.2  setosa     4
 5          5.0         3.6          1.4         0.2  setosa     5
 6          5.4         3.9          1.7         0.4  setosa     6
 7          4.6         3.4          1.4         0.3  setosa     7
 8          5.0         3.4          1.5         0.2  setosa     8
 9          4.4         2.9          1.4         0.2  setosa     9
10          4.9         3.1          1.5         0.1  setosa    10
# ... with 140 more rows
```

But there are various alternative ways these same data could be arranged. Check out some other possibilities:

```{R, echo=F}
# A tibble: 600 x 4
   Species    ID  measurement value
    <fctr> <int>        <chr> <dbl>
 1  setosa     1 Sepal.Length   5.1
 2  setosa     2 Sepal.Length   4.9
 3  setosa     3 Sepal.Length   4.7
 4  setosa     4 Sepal.Length   4.6
 5  setosa     5 Sepal.Length   5.0
 6  setosa     6 Sepal.Length   5.4
 7  setosa     7 Sepal.Length   4.6
 8  setosa     8 Sepal.Length   5.0
 9  setosa     9 Sepal.Length   4.4
10  setosa    10 Sepal.Length   4.9
# ... with 590 more rows
```

```{R}
# A tibble: 300 x 5
   Species    ID organ Length Width
 *  <fctr> <int> <chr>  <dbl> <dbl>
 1  setosa     1 Petal    1.4   0.2
 2  setosa     1 Sepal    5.1   3.5
 3  setosa     2 Petal    1.4   0.2
 4  setosa     2 Sepal    4.9   3.0
 5  setosa     3 Petal    1.3   0.2
 6  setosa     3 Sepal    4.7   3.2
 7  setosa     4 Petal    1.5   0.2
 8  setosa     4 Sepal    4.6   3.1
 9  setosa     5 Petal    1.4   0.2
10  setosa     5 Sepal    5.0   3.6
# ... with 290 more rows
```

```{R}
# A tibble: 300 x 5
   Species    ID dimension Petal Sepal
 *  <fctr> <int>     <chr> <dbl> <dbl>
 1  setosa     1    Length   1.4   5.1
 2  setosa     1     Width   0.2   3.5
 3  setosa     2    Length   1.4   4.9
 4  setosa     2     Width   0.2   3.0
 5  setosa     3    Length   1.3   4.7
 6  setosa     3     Width   0.2   3.2
 7  setosa     4    Length   1.5   4.6
 8  setosa     4     Width   0.2   3.1
 9  setosa     5    Length   1.4   5.0
10  setosa     5     Width   0.2   3.6
# ... with 290 more rows
```

Which of these formats is best is entirely context-dependent. The original format is most space-efficient in terms of storage on disk, but the other formats each lend themselves to different graphical displays and statistical analyses. Converting among them is what `tidyr` is all about.

We'll switch gears here and use the built-in `nasa` dataset for this tutorial. It's stored in a weird format, so we'll start by converting it to a data frame:

```{R}
nasa <- as.data.frame(nasa) %>%
      tbl_df()

nasa

# A tibble: 41,472 x 11
        lat   long month  year cloudhigh cloudlow cloudmid ozone pressure surftemp temperature
      <dbl>  <dbl> <int> <int>     <dbl>    <dbl>    <dbl> <dbl>    <dbl>    <dbl>       <dbl>
 1 36.20000 -113.8     1  1995      26.0      7.5     34.5   304      835    272.7       272.1
 2 33.70435 -113.8     1  1995      20.0     11.5     32.5   304      940    279.5       282.2
 3 31.20870 -113.8     1  1995      16.0     16.5     26.0   298      960    284.7       285.2
 4 28.71304 -113.8     1  1995      13.0     20.5     14.5   276      990    289.3       290.7
 5 26.21739 -113.8     1  1995       7.5     26.0     10.5   274     1000    292.2       292.7
 6 23.72174 -113.8     1  1995       8.0     30.0      9.5   264     1000    294.1       293.6
 7 21.22609 -113.8     1  1995      14.5     29.5     11.0   258     1000    295.0       294.6
 8 18.73043 -113.8     1  1995      19.5     26.5     17.5   252     1000    298.3       296.9
 9 16.23478 -113.8     1  1995      22.5     27.5     18.5   250     1000    300.1       297.8
10 13.73913 -113.8     1  1995      21.0     26.0     16.5   250     1000    300.1       298.7
# ... with 41,462 more rows
```

### gather() and spread()

The `gather` function takes two or more columns, and converts them into a pair of key-value columns. After the input data, the arguments are the names for the new key and value variables to create, and then a specification of the columns to gather. The following example gathers all the climatological variables in the nasa dataset into a single column:

```{R}
nasa %>%
      gather(variable, value, cloudhigh:temperature) %>%
      sample_n(6)

# A tibble: 6 x 6
        lat       long month  year  variable  value
      <dbl>      <dbl> <int> <int>     <chr>  <dbl>
1 36.200000  -63.71304     5  1997  cloudmid   15.5
2 36.200000 -101.27826    11  1998  cloudlow   11.0
3  8.747826 -108.79130     7  2000  surftemp  296.9
4 -6.226087  -76.23478     9  1996 cloudhigh   14.0
5  3.756522  -83.74783    11  1995  pressure 1000.0
6 21.226087  -91.26087     5  1999  cloudmid    7.0
```

`spread` does the inverse of `gather` -- it takes a key and value column, and expands makes each key into its own column. 

```{R}
nasa %>%
      gather(variable, value, cloudhigh:temperature) %>%
      spread(variable, value) %>%
      sample_n(6)

# A tibble: 6 x 11
         lat       long month  year cloudhigh cloudlow cloudmid ozone pressure surftemp temperature
       <dbl>      <dbl> <int> <int>     <dbl>    <dbl>    <dbl> <dbl>    <dbl>    <dbl>       <dbl>
1  16.234783 -108.79130    12  1998       4.5     17.5      6.0   254     1000    299.6       301.0
2  23.721739  -93.76522    11  1998       6.0     26.5     12.0   256     1000    298.7       299.6
3  23.721739  -81.24348     3  1996       4.5     26.5      9.5   274     1000    296.9       295.5
4  -6.226087  -61.20870     2  1997      47.0      6.0     27.5   252     1000    292.2       299.6
5 -11.217391  -86.25217     1  1995       2.0     44.0      4.5   254     1000    297.8       296.9
6  26.217391  -71.22609     1  1998      16.5     30.0     16.5   266     1000    296.9       295.5
```

### unite() and separate()

`unite` takes the values from two or more columns, and pastes them together in a new column. Specify the name of the new column, followed by the columns to unite:

```{R}
nasa %>%
      unite(date, year, month)

# A tibble: 41,472 x 10
        lat   long   date cloudhigh cloudlow cloudmid ozone pressure surftemp temperature
 *    <dbl>  <dbl>  <chr>     <dbl>    <dbl>    <dbl> <dbl>    <dbl>    <dbl>       <dbl>
 1 36.20000 -113.8 1995_1      26.0      7.5     34.5   304      835    272.7       272.1
 2 33.70435 -113.8 1995_1      20.0     11.5     32.5   304      940    279.5       282.2
 3 31.20870 -113.8 1995_1      16.0     16.5     26.0   298      960    284.7       285.2
 4 28.71304 -113.8 1995_1      13.0     20.5     14.5   276      990    289.3       290.7
 5 26.21739 -113.8 1995_1       7.5     26.0     10.5   274     1000    292.2       292.7
 6 23.72174 -113.8 1995_1       8.0     30.0      9.5   264     1000    294.1       293.6
 7 21.22609 -113.8 1995_1      14.5     29.5     11.0   258     1000    295.0       294.6
 8 18.73043 -113.8 1995_1      19.5     26.5     17.5   252     1000    298.3       296.9
 9 16.23478 -113.8 1995_1      22.5     27.5     18.5   250     1000    300.1       297.8
10 13.73913 -113.8 1995_1      21.0     26.0     16.5   250     1000    300.1       298.7
# ... with 41,462 more rows
```

`separate` does the opposite, breaking a column of multi-part values into two or more new columns of atomic values. Specifying the names of the new columns is a rare case when we need to use quotation marks when referring to `tidyverse` variables:

```{R}
nasa %>%
      unite(date, year, month) %>%
      separate(date, c("year", "month"))

# A tibble: 41,472 x 11
        lat   long  year month cloudhigh cloudlow cloudmid ozone pressure surftemp temperature
 *    <dbl>  <dbl> <chr> <chr>     <dbl>    <dbl>    <dbl> <dbl>    <dbl>    <dbl>       <dbl>
 1 36.20000 -113.8  1995     1      26.0      7.5     34.5   304      835    272.7       272.1
 2 33.70435 -113.8  1995     1      20.0     11.5     32.5   304      940    279.5       282.2
 3 31.20870 -113.8  1995     1      16.0     16.5     26.0   298      960    284.7       285.2
 4 28.71304 -113.8  1995     1      13.0     20.5     14.5   276      990    289.3       290.7
 5 26.21739 -113.8  1995     1       7.5     26.0     10.5   274     1000    292.2       292.7
 6 23.72174 -113.8  1995     1       8.0     30.0      9.5   264     1000    294.1       293.6
 7 21.22609 -113.8  1995     1      14.5     29.5     11.0   258     1000    295.0       294.6
 8 18.73043 -113.8  1995     1      19.5     26.5     17.5   252     1000    298.3       296.9
 9 16.23478 -113.8  1995     1      22.5     27.5     18.5   250     1000    300.1       297.8
10 13.73913 -113.8  1995     1      21.0     26.0     16.5   250     1000    300.1       298.7
# ... with 41,462 more rows
```

> **EXERCISE:** Use these `tidyr` functions to recreate one of the alternative formats for the `iris` dataset given in the example at the beginning of this section. Since spreading and gathering requires that each row be uniquely identifiable, start by first adding an "ID" column before reshaping the data frame.

<br>

## Synthesis

By combining the above functions in different ways, you can succinctly and elegantly analyze your data in a very flexible and powerful fashion.

As an example let's say we wanted to find the geographic location in the `nasa` dataset where it's most true over the years that "April showers bring May flowers", using mid-height cloud cover as a rain proxy, and temperature as a flower proxy. A few lines of code and we're there:

```{R}
nasa %>%
      filter(month %in% 4:5) %>%
      select(lat:year, cloudmid, temperature) %>%
      gather(variable, value, cloudmid, temperature) %>%
      unite(var_mo, variable, month) %>%
      spread(var_mo, value) %>%
      group_by(lat, long) %>%
      summarize(r = cor(cloudmid_4, temperature_5)) %>%
      arrange(desc(r))

# A tibble: 576 x 3
# Groups:   lat [24]
          lat      long         r
        <dbl>     <dbl>     <dbl>
 1  36.200000 -83.74783 0.9492370
 2  36.200000 -81.24348 0.9492370
 3  -1.234783 -71.22609 0.9365046
 4  -3.730435 -91.26087 0.9206156
 5  36.200000 -78.73913 0.8949712
 6 -16.208696 -63.71304 0.8909641
 7  -8.721739 -68.72174 0.8893342
 8  -1.234783 -86.25217 0.8868470
 9  11.243478 -78.73913 0.8702793
10  -1.234783 -88.75652 0.8699427
# ... with 566 more rows
```




Challenge Exercise:

> Use a combination of the `storms` dataset and the `babynames` dataset (which you can get using `install.pacakges("babynames"); library(babynames)`) to test whether major hurricanes cause a downtick in the popularity of those hurricane names being used for babies.
