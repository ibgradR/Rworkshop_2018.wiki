#### Difficulty level:

\* Fair

\*\* Hard

\*\*\* Challenge!

### 1
Write a function that will take each element in a vector, substract off the mean, then divide by the standard deviation (i.e. centering and scaling your values). Then use the `runif` and `rnorm` functions to generate vectors >100 numbers. Use your function on these 2 vectors and make a histogram of the scaled values. 
<!---
```{R}

## Write function
ex3 <- function(x){
  avg <- mean(x)
  std.dev <- sd(x)
  
  new.value <- (x - avg)/std.dev
  }

## Create vectors using runif and rnorm
unif.vec <- ex3(runif(200, min= 1, max= 50))
norm.vec <- ex3(rnorm(200, mean= 0, sd= 10))

## Make histograms
hist(unif.vec)
hist(norm.vec)

```
-->



### 2

Write a for loop that will populate a data.frame of dimensions 3x3 with all the unique combinations of red, green, blue and small, medium, and large
<!---
```{R}

## Answer
color <- c("red", "green", "blue")
size <- c("small", "medium", "large")

df <- as.data.frame(matrix(ncol= 3, nrow= 3))
for(i in 1:length(color)){
  for(j in 1:length(size)){
    df[i, j] <- paste(color[i], size[j], sep="/")
  }
}
```
-->

### 3

Lets simulate you are rolling a ten sided die until you get 10, but you want to keep track of all the numbers sampled. To do that, create a vector representing the sequence of dice rolls. The length of the vector is indetermined, it contains only the integers 1 to 10 and number 10 appears only once (the last roll of the die). Repeat this process 1000 times, storing the vectors in a list and then plot a histogram of vector lengths.

<!---
dice.rolls <- list(NA)
for(i in 1:1000){
  d <- sample(x=1:10, size=1)
  while(d[length(d)] != 10){
    d <- c(d, sample(x=1:10, size=1))
  }
  dice.rolls[[i]] <- d
}
hist(sapply(dice.rolls, length))
-->

### 4

You are following a population of 80 adult trees and you expect that forty percent of the population dies every year. Create a vector with the number of trees you expect to find a live every year. For how many years do you expect the population to exist (have more than one individual)?

<!---
p <- 80
t <- 1
while(p[t]>1){
  p<-c(p, p[t]*0.6)
  t<-t+1
}
p
t
-->

### 5

Populate a 5x5 matrix `mat` with random generated numbers. Use loops to extract the upper off diagonal of `mat`.

<!---
mat<-matrix(1:25, ncol=5)
mat

for(i in 1:nrow(mat)){
  for(j in i:ncol(mat)){
    cat(mat[i,j], "\t") #print(mat[i,j]) would work for what was asked
  }
  cat("\n")
}
-->

### 6

Write a function that calculates the sales tax of a product given its price and category. Use the following rates: 
Groceries 0%, Clothes 5%, Alcohol 12 %, Other 7.5%
Test your function!

<!---
SalesTaxCalc<-function(price, category){
  if(!is.numeric(price))
    stop("object price must be numeric")
  if(category == "Grocery"){
    sales.tax <- 0
  } else if(category == "Clothes"){
    sales.tax <- price * 0.05
  } else if(category == "Alcohol"){
    sales.tax <- price * 0.12
  } else if(category == "Other"){
    sales.tax <- price * 0.075
  } else
    stop("unknown category")
  return(sales.tax)
}

SalesTaxCalc(100, "Alcohol")
-->

### 7 

Using for loops and if/else commands, write a function that will create a dataframe that indicates which letters of the alphabet are vowels. Your answer should be a dataframe with 2 columns and 26 rows. One columns lists all the letters of the alphabet, the other column should be a logical vector indicating if it is a vowel or not. (Hint: the command `letters` and `any` may be useful.)
<!---
```{R}

df.letters <- data.frame(letter= letters, vowel= rep(NA, 26), stringsAsFactors = FALSE)

for(i in 1:length(letters)){
  if(any(df.letters[i, "letter"] == c("a", "e", "i", "o", "u"))){
    df.letters[i, "vowel"] <- TRUE
  } else {
    df.letters[i, "vowel"] <- FALSE
  }
}

df.letters

```
-->


### 8

You like to eat at restaurants and want to more easily be able to split the bill among friends and calculate how much of a tip to leave. Write a function that will determine each person's share of the bill and how much tip to leave for a given percent (make sure to round to 2 digits). Use the `message` command to display the output of the function. Example output: `You owe $26.11 plus a 18% tip of $4.7`
<!---
```{R}
dinner.function <- function(bill, people, percent){
  share <- round(bill/people, 2)
  tip <- round(bill*(percent/100)/people, 2)
  message("You owe $", share, " plus an ", percent, "% tip of $", tip )
}

dinner.function(bill= 78.32, people= 3, percent= 18)

```
-->

### 9
Using the `Titanic` dataset write a loop to create a data frame that contains the survival frequency of adult males, adult females, child males and child females. (Hint: the `Titanic` data needs to be converted to a data frame first using `as.data.frame`)

<!---
```{R}
data(Titanic)
titanic.df <- as.data.frame(Titanic)
str(titanic.df)

survival.df <- data.frame(sex= rep(NA, 4), age= rep(NA, 4), survival= as.logical(NA))
Sex <- levels(titanic.df$Sex)
Age <- levels(titanic.df$Age)
count <- 1

for(i in 1:length(Sex)){
  for(j in 1:length(Age)){
  group.sum <- sum(titanic.df[titanic.df$Sex == Sex[i] & titanic.df$Age == Age[j], "Freq"])
  survival.sum <- sum(titanic.df[titanic.df$Sex == Sex[i] &
                                   titanic.df$Age == Age[j] &
                                   titanic.df$Survived == "Yes", "Freq"])
  survival.df[count, "survival"] <- round(survival.sum / group.sum, 4)
  survival.df[count, "sex"] <- Sex[i]
  survival.df[count, "age"] <- Age[j]
  
  count <- count + 1
  }
}
survival.df

```
-->
### 10
**Run a t-test** to determine whether
    average storm wind speed (recorded in the R `storms` dataset) differs significantly between the years 1975-1985 and 2005-2015. You will need the code below to clean the data such that each
    named storm (e.g. 'Amy') has a single *average* wind speed.

``` {r}
library(dplyr)

data('storms')
storms2 <- storms %>% group_by(name) %>% mutate(avg.wind = mean(wind)) # create new data frame with column of average wind
avg.storms <- storms2 %>% distinct(name, year, avg.wind) # create simplified data frame with name, year, and avg wind speed
avg.storms <- as.data.frame(avg.storms) # dplyr outputs tibbles; change class to data frame
```

### 11
**Develop a model** to determine which variables included in the R
    `storms` dataset best explain differences in storm wind speed. [You can find information on basic model testing here](http://www.stat.wisc.edu/~ane/st572/notes/lec05.pdf) as well as [here](http://r-statistics.co/Model-Selection-in-R.html); see section on 'comparing models using ANOVA.'


### 12
As a continuation of Q11 from Day 2, using the merged airbnb + socioeconomic datasets, using a `for` loop, fit separate linear regression models for the relationship between price and percent households below poverty for the three neighbourhoods with the most airbnb listings.


### 13

For this exercise we will use the `babynames` dataset, which contains the frequency of baby names in the US per year from 1880 to 2015 (only names with at least 5 occurences per year are included). First, take a look at the data to understand what the different columns are:

```{R}
install.packages("babynames")
library(babynames)
str(babynames)
```

#### 13.1 \*

How many people with your name were born in the US between 1880 and 2015?

<!---
```{R}
sum(babynames[babynames$name=="Debora", "n"])
```
-->

#### 13.2 \*

How many people with your name were born in the US in the year you were born?

<!---
```{R}
sum(babynames$n[babynames$name=="Debora" & babynames$year==1988])
```
-->

#### 13.3 \*\*

The proportion (`$prop`) of names per year doesn't seem to sum to one. What is going on? What does the column `prop` represent? **Hint:** The aggregate function might help you:

```{R}
aggregate(x = babynames$prop, by = list(babynames$year), FUN = sum)
```

<!---
```{R}
aggregate(x = babynames$prop, by = list(babynames$year, babynames$sex), FUN = sum)
# prop is the proportion of babies of a given sex with that name, per year. 
# that still doesn't sum to 1 because this table excludes names that occured less than 5 times that year.
```
-->

#### 13.4 \*\*

Make a plot showing the proportion of babies with your name per year.

<!---
```{R}
plot(x = babynames$year[babynames$name=="Debora"], 
     y = babynames$prop[babynames$name=="Debora"])
# You'll learn how to do nicer plots on Friday
# There's sometimes two points for the same year, 
```
-->

#### 13.5 

- Make a vector with your name and the names of two other students. 
- Subset the babynames data frame, keeping only data about those names. 
- Use `tapply` to find out who has the most common name.

<!---
```{R}
namelist <- c("Debora", "Daniel", "Benjamin")
groupnames <- subset(babynames, name %in% namelist)
tapply(X = groupnames$n, INDEX = groupnames$name, FUN = sum)
```
-->

### 14

Create a list of mean `Petal.Length` for each of the species in the dataset `iris`. (Hint: What should you be iterating over?)

<!---
```{r}
head(iris)
species <- unique(iris$Species)
#or
#species <- levels(iris$Species)
mean.petal.length <- lapply(X = species, 
                            FUN = function(sp){mean(iris$Petal.Length[iris$Species==sp])})
#or
#mean.petal.lenght <- lapply(X = species, 
#                            FUN = function(sp){mean(iris[iris$Species==sp,"Petal.Length"])})
```
-->

### 15 

Using the `iris` dataset and writing your own function, calculate the difference in mean `Petal.Length` for each species with the mean `Petal.Length` across all species

<!---
```{r}
all.mean <- mean(iris$Petal.Length)
calculate.mean.diff <- function(x){mean(x)-all.mean}
tapply(iris$Petal.Length, iris$Species, calculate.mean.diff)
```
--> 


### 16

Use the `ChickWeights` dataset to make a scatterplot comparing the linear growth rate of chickens on each diet type. To generate the results to plot, use a `for` loop go through each unique diet type, fit a `lm` of weight as a function of time for chickens on that diet, and store the slope of the regression model in a data frame. 

<!---
```{r}
results <- data.frame()
for(diet in unique(ChickWeight$Diet)){
      dietData <- ChickWeight[ChickWeight$Diet == diet,]
      fit <- lm(weight ~ Time, data=dietData)
      results  <- rbind(results,
                        data.frame(diet=diet,
                                   growth_rate=coef(fit)[2]))
}
plot(growth_rate ~ diet, data=results)
```
--> 
