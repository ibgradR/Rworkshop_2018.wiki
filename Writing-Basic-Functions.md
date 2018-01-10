# Creating your own functions

In this section, we're going to break down some of the mystery behind functions, as well as practise the object types and manipulation we learned yesterday.

**Creating functions underpins many of the packages which are available in R** 

Understanding the basis of how they work is great for interpreting help files, error messages, and knowing when it might be best to hand code something, use a package, or write a new function.

## A Very Simple Function

Here's an example of one the simplest functions. Below, we define the function `SquareIt` as multiplying a variable `x` by itself. The curly brackets `{}` designate that there are many lines of code within the function.

```R
# Define the function
SquareIt <- function(x) {
  x*x
}
```
Let's check if it works
```R
> SquareIt(5)
[1] 25
```
But what happens if you try to run it on a character vector? 
```R
> SquareIt("Five")
Error in x * x : non-numeric argument to binary operator
```
It is therefore much better practice to write an input check into all your functions to make sure they will run on the input

## Writing Good Functions

Functions can take many forms, but the following is generic to basic data manipulation:
```R
MyFunction <- function(Input1, Input2, ...) {
 if(... check inputs are of data type expected... == F) {
  stop('Your error message here')
 }
 tempValue1 <- operation(Input1)
 tempValue2 <- operation(Input2)
 tempValue3 <- operation(tempValue1, tempValue2)
 return(tempValue3)
}
```

Where you would then use this function in the style ``` Value1 <- MyFunction(Input1 = MyData1, Input2 = MyData2) ``` with Value1 now equal to tempValue3 in the above.

There are some important things to note about this generic example:
* Whilst it is always best practice to specify ```(Input1 = MyData1, ...)``` you could also simply supply the inputs in the order the function expects them, with R assuming that you have matched the orders correctly. I would guard against this.
* The values inside the braces ```{}``` are not stored - that is you can't call up what 'TempValue2' was. It doesn't exist in the environment
* The ```return()``` argument is how you get things back out of the function. In **almost all cases** you should have your final line as ```return(...)```
* It is optional to put an error clause - or more than one - in your function, but is best practice to do so. I use the ```stop(...)``` function including an error message specifying the problem


## Example - building a mean function

In this example we're going to create a function to calculate a mean value for a vector of numbers.

We'll start with working through the example function, and then remove parts of it to show why each ingredient matters.


Take a look at the following chunk of code, try and figure out the parts, and then run it in R. (Nothing will happen just yet! Just check for no error messages).
```R

NewMean <- function(data) {
  if(is.vector(data) == F) {
    stop('Data is not in vector format')
  }
  if(is.numeric(data) == F) {
    stop('Data is not numeric')
  }
  samplesize <- nrow(data)
  total <- sum(data)
  meanvalue <- total/samplesize
  return(meanvalue)
}
```

We've created a new function which expects a vector of numbers. The function finds out how many rows there are (sample size), adds up the value in each row (total), and then calculates the arithmetic mean from these pieces of information (meanvalue).

We have included two checks at the start of the function to make sure that the object given to the function is in the form expected (a vector of numerical values). If the object isn't a vector, or isn't numeric, the function presents an error and no mean is calculated.

We can test out the function we have created using some toy objects. We'll create a test vector of numbers, a test vector of character strings, and a test matrix of numbers to see how our function handles each.

```R
testv1 <- c(2, 3, 4, 5, 7, 7, 8, 9)
testv2 <- c('two', 'three', 'four', 'five', 'seven', 'seven', 'eight', 'nine')
testv3 <- matrix(c(2, 3, 4, 5, 7, 7, 8, 9), ncol = 2, nrow = 4)
```

Run the function (e.g. ```NewMean(testv1)```) on each of the three vectors.

Compare this to how the native R mean function ```mean(...)``` handles these three test vectors.

What are the differences? Have a think about which of these you might find more useful when handling your data.


### Mini-Exercise
Modify the original function in the following ways to see how the outcomes differ:
* Remove only the vector error check
* Remove only the numeric error check
* Remove the ```return(meanvalue)``` line

**If you are having trouble understanding any of these outcomes, now is the time to ask**

## Main Exercise

As revision from yesterday on different types of variables, objects, and using basic functions - look through this list of challenges and have a go at one or two, and see how far you get. This is freeform time for you to practice what you have learned. Some of the functions below are similar to the code you worked with yesterday.

**Try and think in very small steps. Don't be afraid to use google**

* Create a function which takes a dataframe of mixed numeric and character data columns, and returns only the columns which have numeric data

* Create a function which looks at two different dataframes and identifies if there are any columns identical between the two

* Create a function which takes an all-numeric dataframe and prints out the mean value for each **row** (e.g. you have 10 measurements per individual in separate columns, with each row corresponding to one individual).

Check out the commented example of the code we produced in class for the 3rd exercise [here](https://github.com/ibgradR/Rworkshop_2017/wiki/Creating-Functions-Worked-Example-3)

And the worked example for the 1st exercise [here](https://github.com/ibgradR/Rworkshop_2017/wiki/Creating-Functions-Worked-Example-1)

