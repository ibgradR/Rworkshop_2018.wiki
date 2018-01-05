-   [Introduction](#introduction)
-   [Exploratory data analysis](#exploratory-data-analysis)
    -   [Exercise 1: explore a classic dataset](#exercise-1-explore-a-classic-dataset)
-   [Basic questions in statistics](#basic-questions-in-statistics)
-   [Translating questions into "computer speak": modeling notation](#translating-questions-into-computer-speak-modeling-notation)
    -   [Exercise 2: build models from questions](#exercise-2-build-models-from-questions)
-   [Basic models 1: t-tests](#basic-models-1-t---tests)
-   [Basic models 2: linear regression](#basic-models-2-linear-regression)
-   [Basic models 3: ANOVA](#basic-models-3-ANOVA)
    -   [Exercise 3: statistical analyses](#exercise-3-statistical-analyses)
-   [Additional information](#additional-information)

Introduction
------------

R is language written for statistical computing and graphics. A large
number of statistical methods are *built in* to R, and the vast
remainder have been written as functions in downloadable packages,
making R the perfect tool with which to visualize and analyze data. The
purpose of this section is to introduce you to basic statistical methods
that can be used to ask questions about data.

Exploratory data analysis
-------------------------

**What is exploratory data analysis?**

Exploratory data analysis is an iterative cycle that involves: 
* generating questions about data; 
* searching for answers to these questions by visualizing, transforming, and modeling data; and 
* using what you have learned to generate refine old questions and generate new ones.

This is not a formal process--there are no strict rules! Rather,
exploratory data analysis (EDA) is a state of mind. When doing EDA, you
utilize different techniques in order to investigate the *quality* of
the data being used, as well as whether the data meets expectations. In
a typical data-assessment cycle, I tend to ask the following questions:
1. Can I visualize data in different ways to gain more insight? 
2. How can I assess the normality of my data? 
3. What kinds of broader questions can I ask with this data?

Of course, this is not an exhaustive list--you may take an entirely
different approach to exploring your data! However, it is important to
remember that the goal of any EDA is **to understand the limitations**
(and opportunities) imposed by the nature and structure of your data.

**Why is data exploration important?**

While summary statistics offer a quick and relatively simple way to
assess essential qualities of your data, they can sometimes be
misleading. Let's explore a case in which data visualization is an
important step in data analysis.

    library(ggplot2)
    library(dplyr)

    ## 
    ## Attaching package: 'dplyr'

    ## The following objects are masked from 'package:stats':
    ## 
    ##     filter, lag

    ## The following objects are masked from 'package:base':
    ## 
    ##     intersect, setdiff, setequal, union

    # read in pre-loaded data (included in the 'datasets' package; type ?anscombe for details)
    data('anscombe')

    # take a peek at the data (alternatively, you can type head(anscombe) to see the first 6 columns of the dataset).
    print(anscombe)

    ##    x1 x2 x3 x4    y1   y2    y3    y4
    ## 1  10 10 10  8  8.04 9.14  7.46  6.58
    ## 2   8  8  8  8  6.95 8.14  6.77  5.76
    ## 3  13 13 13  8  7.58 8.74 12.74  7.71
    ## 4   9  9  9  8  8.81 8.77  7.11  8.84
    ## 5  11 11 11  8  8.33 9.26  7.81  8.47
    ## 6  14 14 14  8  9.96 8.10  8.84  7.04
    ## 7   6  6  6  8  7.24 6.13  6.08  5.25
    ## 8   4  4  4 19  4.26 3.10  5.39 12.50
    ## 9  12 12 12  8 10.84 9.13  8.15  5.56
    ## 10  7  7  7  8  4.82 7.26  6.42  7.91
    ## 11  5  5  5  8  5.68 4.74  5.73  6.89

You'll notice that the different datasets included in the anscombe data
look fairly similar. (Here, there are four separate datasets, each with
variables x and y. Dataset 1 contains variables x1 and y1, while dataset
2 contains x2 and y2... and so on.) Let's take a peek at the summary
statistics and see whether they capture similarities between the
datasets:

    # calculate summary statistics (here, mean and variance) using dplyr
    init.stats <- summarise_all(anscombe, funs(mean, var))
    # look at summary statistics for x variables between datasets
    select(init.stats, starts_with('x'))

    ##   x1_mean x2_mean x3_mean x4_mean x1_var x2_var x3_var x4_var
    ## 1       9       9       9       9     11     11     11     11

    # look at summary statistics for y variables between datasets
    select(init.stats, starts_with('y'))

    ##    y1_mean  y2_mean y3_mean  y4_mean   y1_var   y2_var  y3_var   y4_var
    ## 1 7.500909 7.500909     7.5 7.500909 4.127269 4.127629 4.12262 4.123249

    ## Analysis of Variance Table
    ## 
    ## Response: y1
    ##           Df Sum Sq Mean Sq F value  Pr(>F)   
    ## x1         1 27.510 27.5100   17.99 0.00217 **
    ## Residuals  9 13.763  1.5292                   
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## Analysis of Variance Table
    ## 
    ## Response: y2
    ##           Df Sum Sq Mean Sq F value   Pr(>F)   
    ## x2         1 27.500 27.5000  17.966 0.002179 **
    ## Residuals  9 13.776  1.5307                    
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## Analysis of Variance Table
    ## 
    ## Response: y3
    ##           Df Sum Sq Mean Sq F value   Pr(>F)   
    ## x3         1 27.470 27.4700  17.972 0.002176 **
    ## Residuals  9 13.756  1.5285                    
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## Analysis of Variance Table
    ## 
    ## Response: y4
    ##           Df Sum Sq Mean Sq F value   Pr(>F)   
    ## x4         1 27.490 27.4900  18.003 0.002165 **
    ## Residuals  9 13.742  1.5269                    
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

These summary stats are eerily similar! Each dataset has the same mean,
variance, and regression line. We may be tempted to think that these are
nearly identical datasets--but before we jump to that assumption, let's
do what we should have done *in the first place* and plot the datasets.

![](https://github.com/ibgradR/Rworkshop_2018/blob/wiki_files/anscombe.png)

When we visually assess the data, we see that the summary statistics
have led us astray--while each dataset has the same mean, variance, and
regression line, the *structure* of each dataset is wildly different.

Exercise 1: explore a classic dataset
-------------------------------------

Using the `iris` dataset:

1.  Plot Sepal.Length and Sepal.Width.
2.  Calclate the mean, median, min, max, and variance of Sepal.Length
    and Sepal.Width. Print the output.
3.  Make a boxplot of both Sepal.Length and Sepal.Width to visualize the
    summary statistics calculated above.

Basic questions in statistics
----------------------------

1.  What kinds of variables am I dealing with?

For our purposes, we can consider two "classes" of variables:
*categorical* variables, which represent qualitative characteristics
(e.g., hometown, field of study, or political affiliation), and
*numerical* variables, which are qualitative and have meaning as a
measurement. In addition, categorical and numerical variables can also
be *discrete* (i.e., have a finite number of possible values) or
*continuous* (i.e., have an infinite number of possible values). The
types of variables that you are working with determine the kinds of
questions you can ask about your data.

1.  Is my data normal?

The normal (or Gaussian) distribution is the basic model distribution in
statistics. It's so basic, in fact, that R has a specific function that
we can use to generate random data that follow a normal distribution:

    hist(rnorm(1000))

![](https://github.com/ibgradR/Rworkshop_2018/blob/wiki_files/Rnorm_example.png)

A normal distribution is simply a continuous probability disbribution
with a mean of 0 and a standard deviation of 1. The majority of the
following statistical tests **assume that the data you are using follows
a normal distribution**. For a brief overview of ways to assess
normality in R, see the section "visually assessing normality" below.

Translating questions into "computer speak": modeling notation
--------------------------------------------------------------

When writing a statistical model in R, we must take care to use the
proper notation in order for our model to be correctly translated from
"human speak" to "computer speak". Because computers are logical and
precise, we use precise notation to define our questions about data.

Let us explore modeling notation by asking questions about the `mtcars`
dataset.

    data(mtcars) # load built-in dataset
    head(mtcars) # peek at first few rows of data

    ##                    mpg cyl disp  hp drat    wt  qsec vs am gear carb
    ## Mazda RX4         21.0   6  160 110 3.90 2.620 16.46  0  1    4    4
    ## Mazda RX4 Wag     21.0   6  160 110 3.90 2.875 17.02  0  1    4    4
    ## Datsun 710        22.8   4  108  93 3.85 2.320 18.61  1  1    4    1
    ## Hornet 4 Drive    21.4   6  258 110 3.08 3.215 19.44  1  0    3    1
    ## Hornet Sportabout 18.7   8  360 175 3.15 3.440 17.02  0  0    3    2
    ## Valiant           18.1   6  225 105 2.76 3.460 20.22  1  0    3    1

We can first ask *"how does the weight of a car affect its efficiency?"*
We can translate this question into a basic model: miles per gallon
(mpg) is determined by car weight (wt), or:

`mtcars$mpg ~ mtcars$wt`

The **dependent** variable here is mpg, while the **independent**
variable is weight. The tilde (~) can be read as "is modeled as a
function of"; that is, the model above makes the statement *miles per
gallon is modeled as a function of weight.*

We can use this notation when fitting **a linear model**, or a
regression of mpg on wt:

    basic.fit <- lm(mtcars$mpg ~ mtcars$wt)

Additional explanatory variables can be added into this basic model.
Perhaps we want to know whether both weight and horsepower determine the
miles per gallon of a given car. We can *additively* include horsepower
in our model:

    multi.fit <- lm(mtcars$mpg ~ mtcars$wt + mtcars$hp)

Perhaps we feel that the above model is inadequate, and we should
include the *interaction* between weight and horsepower in our model. In
R, this can be achieved in two ways:

    inter.fit1 <- lm(mtcars$mpg ~ mtcars$wt + mtcars$hp + mtcars$wt:mtcars$hp)
    inter.fit2 <- lm(mtcars$mpg ~ mtcars$wt*mtcars$hp)

`inter.fit1` and `inter.fit2` are **identical**. The first uses the
symbol `:`, which signifies that *only* the interaction between the
variables `wt` and `hp` should be included as the third term in our
model. That is, when using `:` you only model the interaction, not the
variables themselves. However, the second model uses the term `*`, which
signifies that both the interaction between variables *as well as* the
variables themselves should be included.

There are a wide variety of symbols that we can use to ask questions of
our data in R; these are summarized in the table below.
![](https://github.com/ibgradR/Rworkshop_2018/blob/wiki_files/notation_table.png)

It is critical to remember that you determine how to build a model
**based on the question that you wish to ask of your data**. Your
modeling should be question-driven; always remain in the driver's seat
of your analyses!

Exercise 2: build models from questions
---------------------------------------

1. Translate the following into model notation: "`iris` sepal length is determined by all petal measurements, as well as the interaction between sepal length and petal length."
2. Look at the other variables included in `mtcars`. Which of these do you think most influences the miles per gallon of a given model? Write out a statement in your comments, then model this statement using proper notation. 

Basic models 1: t-tests
-----------------------
forthcoming 

Basic models 2: linear regression
---------------------------------

A basic regression model describes the linear relationship between a
predictor variable (x) and a response variable (y) using `lm()`:

    lm.basic <- lm(mpg ~ wt, data = mtcars)

This model is of the form
*Y*<sub>*i*</sub> = *β*<sub>0</sub> + *β*<sub>1</sub>*X*<sub>*i*</sub> + *ϵ*<sub>*i*</sub>,
and therefore has both an intercept and a slope (remember
*y* = *m**x* + *b*?). You can assess these parameters, as well as the
p-value of the model, using the following:

    summary(lm.basic)

    ## 
    ## Call:
    ## lm(formula = mpg ~ wt, data = mtcars)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -4.5432 -2.3647 -0.1252  1.4096  6.8727 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)  37.2851     1.8776  19.858  < 2e-16 ***
    ## wt           -5.3445     0.5591  -9.559 1.29e-10 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 3.046 on 30 degrees of freedom
    ## Multiple R-squared:  0.7528, Adjusted R-squared:  0.7446 
    ## F-statistic: 91.38 on 1 and 30 DF,  p-value: 1.294e-10

    names(lm.basic) ## take a peek at the kinds of summary statistics that may be accessed

    ##  [1] "coefficients"  "residuals"     "effects"       "rank"         
    ##  [5] "fitted.values" "assign"        "qr"            "df.residual"  
    ##  [9] "xlevels"       "call"          "terms"         "model"

    summary(lm.basic)$coefficients

    ##              Estimate Std. Error   t value     Pr(>|t|)
    ## (Intercept) 37.285126   1.877627 19.857575 8.241799e-19
    ## wt          -5.344472   0.559101 -9.559044 1.293959e-10

The development of linear models is the heart of regression analysis-—it
typically is the first model run in order to test the relationship
between two variables. A regression model begins with a stated
hypothesis about cause and effect: the value of the x variable
determines the value of the y variable. Hypotheses can be
straightforward, e.g. island area determines diversity, or they can be
less sure of the direction of influence, e.g. do predators control
abundance of prey, or do prey control abundance of predators?

Basic models 3: ANOVA
---------------------
forthcoming

### Exercise 3: statistical analyses
1.
2.
3.

Additional information
----------------------

#### Visually assessing normality

Knowing this, **how can we assess normality?** We can use data
visualization to determine whether our data are normally distributed.

**1. Residuals vs. fits** plot()

**2. Histogram of residuals**
