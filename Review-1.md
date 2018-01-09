### 1

Using excel, make a spreadsheet with 5 rows and 3 columns filled with any numbers you 
want. Save this file with Comma Separated Values (CSV) as "CanYouImportMe.csv" in a folder 
anywhere you'd like on your computer. Use the read.table() function in R to import the 
file and assign it to 'dat'. What is the class of 'dat'? Find the mean of the first column.

(Hint: look up the help menu for the read.table() function, scroll down and check out the 
'sep' argument). 

<!---
```{R}
## Answer
setwd("Users/benkarin/Rworkshop2018")
dat <- read.table(file = "CanYouImportMe.csv", sep = ",")
class(dat)
mean(dat[,1])
```
-->


### 2

Assign the path of the working directory to its own variable _dir_. Assign the string "CanYouImportMe.csv" from the previous question to another variable _fileName_. Using the paste() function, combine these strings with a "/" between and use this output to load the table in with the read.csv() function. Congrats! You figured out how to load the file in no matter what the working directory is!

<!---
```{R}
## Answer
dir <- getwd()
fileName <- "CanYouImportMe.csv"
newFileName <- paste(dir, filename, sep = "/")
read.table(newFileName, sep = ",")
```
-->


### 3

On one line, use two logical operator statements to find which values of vector _v_ below that are greater than or equal to 10 AND less than 21. Now, find the values that are less than 10 OR greater than 30 OR exactly equal to 15. Output should be a logical vector of same length as vector _v_.

```R
v <- c(7, 21, 9, 10, 12, 15, 20, 30, 18, 54, 1)
```

<!---
```{R}
## Answer
v > 10 & v < 21
v < 10 | v > 30 | v == 15
```
-->


### 4

Use the length() function to find the length of the 3rd item in this list. Now write an expression to determine if the 10th element of the 3rd item in this list is less than 20.
```R
tryMe <- list(c(55:72), c(75:100), c(14:45), c(71:80), c(51:500))
```

<!---
```{R}
## Answer
length(tryMe[[3]])
tryMe[[3]][10] < 20
```
-->


### 5
Make a vector that is composed of a sequence of the numbers one through 5, repeated 8 times by iteratively using the c() command and overwriting the previous vector. Now, do the same thing using the seq() and rep() commands.

<!---
```{R}
## Answer
vector <- c(1, 2, 3, 4, 5)
vector <- c(vector, vector)
vector <- c(vector, vector)
vector <- c(vector, vector)

rep(x = seq(from = 1, to = 5, by = 1), times = 8)
```
-->


### 6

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

### 7

Run the following code to create data frame, `df2`, then replace all the NAs with zero and then subset it with all mass values less than 5.


```R
treatment <- rep(c("A", "B", "C"), 20)
mass <- runif(60, 0, 20)
mass[sample(60, 10)] <- NA

df2 <- data.frame(treatment= treatment, mass= mass)
```
<!---
```R
## Answer
df2$mass[is.na(df2$mass)] <- 0
df3 <-  df2[df2$mass < 5, ]
str(df3)
```
-->

### 8

Use the `iris` data set to calculate the difference between sepal length and sepal width for the setosa species. Then make a boxplot of these values. 
<!---
```{R}
## Answer
setosa.df <- iris[iris$Species == "setosa", ]
setosa.df$sepal.diff <- setosa.df$Sepal.Length - setosa.df$Sepal.Width
boxplot(setosa.df$sepal.diff)
```
-->

### 9
Using the built-in `chickwts` dataset and the `boxplot` function, make a boxplot showing chicken weight as a function of feed type. Next use the `mean` function and a logical indexing expression to find the average weight of chickens that are fed horsebeans.
<!---
```{R}
## Answer
boxplot(weight ~ feed, data=chickwts)
mean(chickwts$weight[chickwts$feed == "horsebean"])
```
-->


### 10

Download the PanTHERIA [dataset](https://github.com/ibgradR/Rworkshop_2018/blob/master/datasets/PanTHERIA_1-0_WR93_Aug2008.txt) of mammals body mass (which is public and available at [here](http://esapubs.org/archive/ecol/e090/184/)), then:

1. Use the function `read.table` to load the file into R (you will have to set many paramenters of the function).
1. Explore the dataset, for example using the functions `str`, `dim`, and `head`.
1. What indicates a missing value for a entry in the table? Change all of them to `NA`.
1. Plot a histogram of the log of body mass (which is under the header X5.1_AdultBodyMass_g) for all mammals and another histogram for Primates only. (Challenge: plot them side by side! Hint look up function `par` argument `mfrow`)
1. Read the help file of the function `table`. Knowing that each species appears only once in the dataset, can you use this function to find the number of species in each Order?

<!---
```{r, eval=FALSE, echo=FALSE}
pantheria<-read.table("PanTHERIA_1-0_WR93_Aug2008.txt", header = TRUE, sep="\t")
str(pantheria)
dim(pantheria)
pantheria[pantheria==-999]<-NA
par(mfrow=c(1,2))
hist(log(pantheria$X5.1_AdultBodyMass_g), main="Body Mass of Mammals", xlab = "Log Mass (g)")
hist(log(pantheria$X5.1_AdultBodyMass_g[pantheria$MSW93_Order=="Primates"]), main = "Body Mass of Primates", xlab = "Log Mass (g)")
table(pantheria$MSW93_Order)
```
-->

### 11
As a complement to the AirBnB pricing dataset, we have additional socioeconomic data for various neighborhoods in Chicago provided by the state, and we would like to integrate that into our dataset (https://data.cityofchicago.org/Health-Human-Services/Selected-socioeconomic-indicators-by-neighborhood/i9hv-en6g/data)
The data can be downloaded through the following link [.csv file](https://raw.githubusercontent.com/ibgradR/Rworkshop_2018/master/datasets/chicagoEconomicIndicators.csv)
* How many of the neighborhoods in the socioeconomic dataset are in the airbnb dataset
* Merge the two datasets by neighborhood using the `merge` function
* Using the function `plot`, plot a scatterplot of the price of AirBnB listings as a function of the percentage of households below poverty for their respective neighborhoods [Hint: You may have to log-transform the price for a clearer picture]

<!---
```{R}
airbnbChicagoData <- read.csv("airbnb_chicago_2015-10-03.csv")
socioecon <- read.csv("chicagoEconomicIndicators.csv")
names(socioecon)[names(socioecon) == "COMMUNITY.AREA.NAME"] <- "neighborhood"
airbnbChicagoData <- merge(socioecon, airbnbChicagoData, by = "neighborhood")
plot(log(price)~ PERCENT.HOUSEHOLDS.BELOW.POVERTY, data = airbnbChicagoData)
```
-->
