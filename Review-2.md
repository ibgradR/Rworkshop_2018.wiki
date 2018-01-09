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

Write a for loop that will populate a data.frame with all the unique combinations of red, green, blue and small, medium, and large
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


### 6

Write a function that calculates the sales tax of a product given its price and category. Use the following rates: 
Groceries 0%, Clothes 5%, Alcohol 12 %, Other 7.5%
Test your function!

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
Load the R `storms` dataset. **Run a t-test** to determine whether
    average storm wind speed differs significantly between 1975
    and 2015. (Hint: you will need to clean the data such that each
    named storm (e.g. 'Amy') has a single *average* wind speed. Refer to
    the dplyr page or this cheat sheet for help with data wrangling!)

### 11
**Develop a model** to determine which variables included in the R
    `storms` dataset best explain differences in storm wind speed. [You can find information on basic model testing here.](http://r-statistics.co/Model-Selection-in-R.html)


### 12
As a continuation of Q11 from Day 2, using the merged airbnb + socioeconomic datasets, using a `for` loop, fit separate linear regression models for the relationship between price and percent households below poverty for the three neighbourhoods with the most airbnb listings.


 