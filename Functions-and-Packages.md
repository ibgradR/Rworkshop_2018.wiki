## Anatomy of a function

### Function

_Functions_ perform actions. You can recognize a function because they are followed by parentheses.

You can view the function by typing the function name

```R
> log
```

You run the function using parentheses

```R
> log()
```

### Arguments

Functions take _arguments_, which you write inside the parentheses. Arguments designate what information to perform the function's action on and any other settings the function has.

```R
> log(x=3) # has one argument x
[1] 1.098612
> log(x=3, base=10) # has two arguments x and base
[1] 0.4771213
```

### Value

The output of a function is its _value_.

```R
> log(x=3, base=10)
[1] 1.098612
> a <- log(x=3, base=10) # assigning this function's value to a variable
> a
[1] 1.098612
```

## Help files or `?`*function* or `help(`*function*`)`

Documentation in R is really quite good once you know how to read it.  If you need to find out more about a function (what arguments it takes, what value it returns) you can run:
```R
> ?log
```

or

```R
> help(log)
```

Likewise, the ability to read help files you come across online and understand community contributed advice is important.  This is why we are emphasizing learning some terminology (so when someone tells you your code is missing an argument, you'll know what that means!).

### "log{base}"
In the upper-left hand corner, you see a function name followed by a word in squiggly brackets.  That word is the **package** that the function is bundled into.  So if you're Googling around and come across the help file for a function you really want to use, you know where to find it.

### Description
Describes the purpose of the function or group of functions.

### Usage
Notice there are more functions there than just the one we looked up (`log()`).  These functions are all somehow closely related.  For more related functions, there is a section in the help file **See Also** that is also useful.

### Arguments
Lists arguments, what format/data type they should each be.

* **Ordering**. R picks up the arguments in order. If you are giving a function its arguments out of order or skipping certain arguments, you need to tell it what argument you're filling in.

```R
log(x=3, base=10)
log(3, 10)
log(10, 3)
log(10, x=3)
```

* **Defaults**.  Notice that some arguments are set ("=") in the definition of the function.  This is the default for that argument.  If you do not redefine it when you run your function, R uses that value.

### Details
This section often includes more detailed description of the function's purpose, equations it uses, what each option for an argument means, occasionally opinions.

### Value
The output of the function is its _value_.  This bit of documentation should tell you what type of object is returned.

### Examples
Examples are great.  If you still are unsure how to use a function, run through the examples on the help page.  You can also automatically run the examples for a function using `example(`_functionName_`)`

## When you're lost

People who have coded for years still Google everything all the time.  Even little simple things.  Community-driven resources, like StackOverflow, are your friends.


### Exercise:
Using `seq()`, make a variable `every.other` such that when I run

    > every.other

it returns:

    "1.1" "1.6" "2.1" "2.6" "3.1" "3.6" "4.1" "4.6" "apple"


## Packages

Packages are thematically bundled functions.  The functions in a package are often written to perform very specialized actions.  These packages are a result of R's open-source, and usually if you need to do something, someone has written a package for it.

Examples of thematic packages:  
+ `ape`: Analyses of Phylogenetics and Evolution  
+ `vegan`: Community Ecology Package  
+ `wesanderson`: A Wes Anderson Palette Generator

There are two steps to being able to actually use any function that is bundled in a package.

### 1. *Install* the package

You need to download and install the package.  Once this is done, it's on your computer and you don't have to do this step again.  We'll need a package called `ggplot2` later on in this workshop.  You can install it using:

```R
> install.packages("ggplot2")
```

Notice our use of quotation marks.  What's the difference between running this and:

```R
> install.packages(ggplot2)
```

We'll actually need a few packages for the rest of this workshop: `plyr` and `reshape2`.

```R
> install.packages(c("plyr","reshape2"))
```

### 2. *Load* the package

To save on memory, R doesn't keep around every function from every package you've ever downloaded ready for you to use.  Every time you want to use a function in a package, you have to tell R you need it.

```R
> library(ggplot2)
```

Since you only need to do this once, it's best to put it at the very top of your script, run it once at the start of your session, and move on.

```R
# Here's an R script that I'm writing that I need a few packages for
# install.packages(c("ggplot2","plyr","reshape2"))
library(ggplot2)
library(plyr)
library(reshape2)
```


## Working directory and workspace

### Working directory
When importing or exporting data into R, it needs to know where to find files on your computer, this is called the working directory. Any thing that you want to import/export outside your working directory needs the entire pathway specified, or you need to change the working directory first. You often will only set the directory once at the beginning of a session.

Here's an analogy for how to think about the working directory. Think of your computer as a big library with many rooms, and you are in your office (R) with no time to go to the library yourself, but you desperately need a book (file). Fortunately, you have an undergrad (usually a read/write command in R) that is willing to go down there for you, but he can only grab one book at a time and he needs to know which room it's in (the directory path) and once he's there the title of the book (file name). You only have one undergrad, so if the librarian adds a book while the undergrad is away, he will be able to get it next time he goes.

```R
# To print your current working directory
getwd()

# To change your working directory
setwd("/Users/Lucy/RWorkshop2017")
```

You can also change your working directory manually in RStudio by clicking `Session > Set Working Directory > Choose Directory`. You'll see this prints a setwd() line in the console, and you can copy this into your script to easily run it the next time you want to use your script.

### Workspace

Your workspace is the collection of all the variables you've defined.  You can easily see what those are in R Studio's "Environment" window.  You have the option to save all your variables using `save.image()` or specific objects using `save()`.  Remember, unless you tell it otherwise, anything you save will go into your current working directory.


### Exercise

1. Make a folder somewhere on your computer for this workshop.

2. Set that folder as your working directory.