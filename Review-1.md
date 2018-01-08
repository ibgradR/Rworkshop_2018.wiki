### 0.1

Using excel, make a spreadsheet with 5 rows and 3 columns filled with any numbers you 
want. Save this file with Comma Separated Values (CSV) as "CanYouImportMe.csv" in a folder 
anywhere you'd like on your computer. Use the read.table() function in R to import the 
file and assign it to 'dat'. What is the class of 'dat'? Find the mean of the first column.

(Hint: look up the help menu for the read.table() function, scroll down and check out the 
'sep' argument). 

### 0.2

Assign the path of the working directory to its own variable _dir_. Assign the string "CanYouImportMe.csv" from the previous question to another variable _fileName_. Using the paste() function, combine these strings with a "/" between and use this output to load the table in with the read.csv() function. Congrats! You figured out how to load the file in no matter what the working directory is!

### 0.3

On one line, use two logical operator statements to find which values of vector _v_ below that are greater than or equal to 10 AND less than 21. Now, find the values that are less than 10 OR greater than 30 OR exactly equal to 15. Output should be a logical vector of same length as vector _v_.

```R
v <- c(7, 21, 9, 10, 12, 15, 20, 30, 18, 54, 1)
```

### 0.4

Use the length() function to find the length of the 3rd item in this list. Now write an expression to determine if the 10th element of the 3rd item in this list is less than 20.
```R
tryMe <- list(c(55:72), c(75:100), c(14:45), c(71:80), c(51:500))
```

### 0.5
Make a vector that is composed of a sequence of the numbers one through 5, repeated 8 times by iteratively using the c() command and overwriting the previous vector. Now, do the same thing using the seq() and rep() commands.


### 1

Using the `rep`, and `runif` functions, create a dataframewith 3 columns and 6 rows. The columns should include a numeric class, logical class, and factor class.

<!---
```{R}
## Answer
df1 <- data.frame(values= runif(6, 0, 20), 
                 category= rep(c("S", "M", "L"), 2), 
                 damaged= rep(c(TRUE, FALSE), 3))
str(df1)
```
-->

### 2

In the following data frame, `df2`, replace all the NAs with zero and then subset it with all mass values less than 5.
<!---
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
-->

### 3

Use the `iris` data set to calculate the difference between sepal length and sepal width for the setosa species. Then make a boxplot of these values. 
<!---
```{R}
## Answer
setosa.df <- iris[iris$Species == "setosa", ]
setosa.df$sepal.diff <- setosa.df$Sepal.Length - setosa.df$Sepal.Width
boxplot(setosa.df$sepal.diff)

```
-->
### 4

You like to eat at restaurants and want to more easily be able to split the bill among friends and calculate how much of a tip to leave. Write a function that will determine each person's share of the bill and how much tip to leave for a given percent (make sure to round to 2 digits). Use the `message` command to display the output of the function for example `You owe $26.11 plus a 18% tip of $4.7`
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




