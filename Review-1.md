
## Exercises after Monday January, 8


### 1

Using the `rep`, and `runif` functions, create a dataframewith 3 columns and 6 rows. The columns should include a numeric class, logical class, and factor class.

```{R}
## Answer
df1 <- data.frame(values= runif(6, 0, 20), 
                 category= rep(c("S", "M", "L"), 2), 
                 damaged= rep(c(TRUE, FALSE), 3))
str(df1)

```

### 2

In the following data frame, `df2`, replace all the NAs with zero and then subset it with all mass values less than 5.

```{R}
treatment <- rep(c("A", "B", "C"), 20)
mass <- runif(60, 0, 20)
mass[sample(60, 10)] <- NA

df2 <- data.frame(treatment= treatment, mass= mass)

## Answer
df2$mass[is.na(df2$mass)] <- 0
df3 <-  df2[df2$mass < 5, ]
str(df3)

```

### 3

Write a function that will take each element in a vector, substract off the mean, then divide by the standard deviation (i.e. centering and scaling your values). Then use the `runif` and `rnorm` functions to generate vectors >100 numbers. Use your function on these 2 vectors and make a histogram of the scaled values. 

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

### 4

Use the `iris` data set to calculate the difference between sepal length and sepal width for the setosa species. Then make a boxplot of these values. 

```{R}

## Answer
setosa.df <- iris[iris$Species == "setosa", ]
setosa.df$sepal.diff <- setosa.df$Sepal.Length - setosa.df$Sepal.Width
boxplot(setosa.df$sepal.diff)

```

### 5

You like to eat at restaurants and want to more easily be able to split the bill among friends and calculate how much of a tip to leave. Write a function that will determine each person's share of the bill and how much tip to leave for a given percent (make sure to round to 2 digits). Use the `message` command to display the output of the function for example `You owe $26.11 plus a 18% tip of $4.7`

```{R}
dinner.function <- function(bill, people, percent){
  share <- round(bill/people, 2)
  tip <- round(bill*(percent/100)/people, 2)
  message("You owe $", share, " plus an ", percent, "% tip of $", tip )
}

dinner.function(bill= 78.32, people= 3, percent= 18)

```


## Exercises after Wednesday January, 10

### 6

Write a for loop that will populate a data.frame with all the unique combinations of red, green, blue and small, medium, and large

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


### 7 

Using for loops and if/else commands, write a function that will create a dataframe that indicates which letters of the alphabet are vowels. Your answer should be a dataframe with 2 columns and 26 rows. One columns lists all the letters of the alphabet, the other column should be a logical vector indicating if it is a vowel or not. (Hint: the command `letters` and `any` may be useful.)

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

### 8
Using the `Titanic` dataset write a loop to create a data frame that contains the survival frequency of adult males, adult females, child males and child females. (Hint: the `Titanic` data needs to be converted to a data frame first using `as.data.frame`)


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
