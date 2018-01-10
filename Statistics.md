-   [Introduction](#introduction)
-   [Exploratory data analysis](#exploratory-data-analysis)
    -   [Exercise 1: explore a classic dataset](#exercise-1-explore-a-classic-dataset)
-   [Basic questions in statistics](#basic-questions-in-statistics)
-   [Translating questions into "computer speak": modeling notation](#translating-questions-into-computer-speak-modeling-notation)
    -   [Exercise 2: build models from questions](#exercise-2-build-models-from-questions)
-   [Basic models 1: t-tests](#basic-models-1-t-tests)
    -   [Exercise 3: t-tests](#exercise-3-t-tests)
-   [Basic models 2: linear regression](#basic-models-2-linear-regression)
    -   [Exercise 4: linear regression](#exercise-4-linear-regression)
-   [Basic models 3: ANOVA](#basic-models-3-anova)
    -   [Exercise 5: ANOVA](#exercise-5-anova)
-   [Useful packages](#useful-packages)

**To follow along, [you can download a clean version of this script here](https://github.com/ibgradR/Rworkshop_2018/blob/master/datasets/statistics_runthrough.R).**

**[Please download this script](https://github.com/ibgradR/Rworkshop_2018/blob/master/exercises/statistics_exercises_blank.R), which will help make the exercises run more smoothly.**

Introduction
------------

R is a language written for statistical computing and graphics. A large
number of statistical methods are *built in* to R, and a vast majority of the 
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

### Exercise 1: explore a classic dataset

Using the `iris` dataset:

1.  Plot Sepal.Length and Sepal.Width.
2.  Calclate the mean, median, min, max, and variance of Sepal.Length
    and Sepal.Width. Print the output.
3.  Make a boxplot of both Sepal.Length and Sepal.Width to visualize the
    summary statistics calculated above.

Basic questions in statistics
-----------------------------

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
a normal distribution**.

Translating questions into "computer speak": modeling notation
--------------------------------------------------------------

When writing a statistical model in R, we must take care to use the
proper notation in order for our model to be correctly translated from
"human speak" to "computer speak". Because computers are logical and
precise, we use precise notation to define our questions about data.

Let us explore modeling notation by asking questions about the `mtcars`
dataset.

    data('mtcars') # load built-in dataset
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

### Exercise 2: build models from questions

1.  Translate the following into a model: "`iris` sepal length is
    determined by all other petal measurements, as well as the interaction
    between sepal length and petal length."
2.  Look at the other variables included in `mtcars`. Which of these do
    you think most influences the miles per gallon of a given model?
    Write out a statement in your comments, then model this statement
    using proper notation.

Basic models 1: t-tests
-----------------------

One of the most common statisitcal tests used in preliminary data
analysis is the t-test, which is used to determine whether samples could
have been drawn from the same distribution. In other words, t-tests aim
to determine whether sample means are significantly different.
Significance is determined based on a t-critical value; if the
t-statistic (a measurement of the size difference between samples
relative to their variation) is greater than a t-critical value
determined by the sample size of your data, the difference between
samples is *statistically significant.*

### 1-sample t-tests; paired t-tests

1-sample t-tests *compare a sample mean to a value determined by the
null hypothesis* (e.g., average eggs produced by happy chickens at Point
Reyes weigh 30 ounces). Paired t-tests act similarly; they calculate
differences between paired observations (e.g., extent of leaf damage by
herbivores before and after treatment with pesticide), then perform a
1-sample t-test on the differences.

**1-sample t-tests:** 
* determine whether the true mean of a given
sample (*μ*) indicates that the sample was drawn from a population with
a known mean (*m*<sub>0</sub>) 
* have a null hypothesis
*H*<sub>0</sub> : *μ* = *m*<sub>0</sub> (i.e., the true mean does not
differ from the comparison value) 
* test whether *μ* is *either*
greater than, less than, or not equal to *m*<sub>0</sub>

Let's see a 1-sample t-test in action. Perhaps we think that Coca-Cola
is cheating its customers out of a good drink by underfilling 500 mL
bottles of soda:

    vols <- runif(15, min = 490, max = 500) # randomly generate 15 numbers between 490 and 500
    t.test(vols, mu = 500, alternative = 'less', conf.level = 0.99) # run a 1-sample t-test with the alternative hypothesis that the true mean is less than 500 mL; set the confidence level to 0.99 (alpha = 0.01)

    ## 
    ##  One Sample t-test
    ## 
    ## data:  vols
    ## t = -8.0867, df = 14, p-value = 6.038e-07
    ## alternative hypothesis: true mean is less than 500
    ## 99 percent confidence interval:
    ##      -Inf 495.9286
    ## sample estimates:
    ## mean of x 
    ##  493.9724

Here we see that we can reject the null hypothesis--looks like our
lawsuit against the greedy soda giants will stand up in court!

**Paired t-tests:** 
* determine whether the mean of the differences
between two paired samples differs significantly from 0 
* have a null
hypothesis *H*<sub>0</sub> : *μ*<sub>*d*</sub> = *μ*<sub>0</sub> (i.e.,
the population mean of the differences *μ*<sub>*d*</sub> equals the
hypothesized mean of the differences *μ*<sub>0</sub>) 
* test whether
*μ*<sub>*d*</sub> is *either* greater than, less than, or not equal to
*μ*<sub>0</sub>

Let's create a paired dataset to see how these tests work. Say we are
investigating the weight of mice before and after some treatment:

    before <- c(200.1, 190.9, 192.7, 213, 241.4, 196.9, 172.2, 185.5, 205.2, 193.7)
    after <- c(392.9, 393.2, 345.1, 393, 434, 427.9, 422, 383.9, 392.3, 352.2)
    weights <- as.data.frame(cbind(before, after))

    t.test(weights$before, weights$after, paired = TRUE)

    ## 
    ##  Paired t-test
    ## 
    ## data:  weights$before and weights$after
    ## t = -20.883, df = 9, p-value = 6.2e-09
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -215.5581 -173.4219
    ## sample estimates:
    ## mean of the differences 
    ##                 -194.49

As with 1-sample t-tests, the R call is the same: `t.test()` is an
all-encompassing command that allows you to specify which test you wish
to perform.

As a reminder, be sure that **always make sure that the tests you wish
to perform are appropriate for your data**. Both 1-sample and paired
t-tests require that the dependent variable be continuous and
approximately normally distributed and assumes that observations are
independent.

### 2-sample t-tests

2-sample t-tests follow the same logic: they assume that both groups are
drawn from normal distributions, with a null hypothesis that the two
means are equal (*H*<sub>0</sub> : *μ*<sub>1</sub> = *μ*<sub>2</sub>),
and an alternative hypothesis (*H*<sub>*a*</sub>) that they are not.

We can use the built-in dataset `diamonds` to assess whether diamonds of
"Premium" and "Very Good" quality are different (or whether we're paying
extra for a label):

    data('diamonds')
    head(diamonds) # this dataset contains ~54,000 observations of diamonds of varying quality. Let's assess whether the price of 'Very Good' and 'Premium' diamonds differs significantly:

    ## # A tibble: 6 x 10
    ##   carat       cut color clarity depth table price     x     y     z
    ##   <dbl>     <ord> <ord>   <ord> <dbl> <dbl> <int> <dbl> <dbl> <dbl>
    ## 1  0.23     Ideal     E     SI2  61.5    55   326  3.95  3.98  2.43
    ## 2  0.21   Premium     E     SI1  59.8    61   326  3.89  3.84  2.31
    ## 3  0.23      Good     E     VS1  56.9    65   327  4.05  4.07  2.31
    ## 4  0.29   Premium     I     VS2  62.4    58   334  4.20  4.23  2.63
    ## 5  0.31      Good     J     SI2  63.3    58   335  4.34  4.35  2.75
    ## 6  0.24 Very Good     J    VVS2  62.8    57   336  3.94  3.96  2.48

    vgood <- diamonds %>% filter(cut == 'Very Good') # create a subset based on cut category
    premium <- diamonds %>% filter(cut == 'Premium')

    t.test(vgood$price, premium$price, alternative = 'less', conf.level = 0.99) # test whether price is significantly different

    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  vgood$price and premium$price
    ## t = -11.696, df = 25844, p-value < 2.2e-16
    ## alternative hypothesis: true difference in means is less than 0
    ## 99 percent confidence interval:
    ##       -Inf -482.6497
    ## sample estimates:
    ## mean of x mean of y 
    ##  3981.760  4584.258

    t.test(vgood$carat, premium$carat, alternative = 'less', conf.level = 0.99) # test whether carat measurements are significantly different

    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  vgood$carat and premium$carat
    ## t = -14.121, df = 25863, p-value < 2.2e-16
    ## alternative hypothesis: true difference in means is less than 0
    ## 99 percent confidence interval:
    ##         -Inf -0.07147527
    ## sample estimates:
    ## mean of x mean of y 
    ## 0.8063814 0.8919549

It appears that our theories continue to be unfounded--while very good
diamonds cost significantly less (i.e., have a significantly different,
and lesser, price) than premium diamonds, they also have a significantly
different, and lower, carat rating.

So, in short, t-tests are useful for determining whether samples
actually differ! In addition, there are many ways to customize a t-test.
**Just be sure to *think* about your data, and the questions you wish to
ask of it, before diving into test.**

### Exercise 3: t-tests

1.  Run a two sample, one-sided t-test (i.e., using
    *H*<sub>*a*</sub> : *μ*<sub>1</sub> &lt; *μ*<sub>2</sub> or
    *H*<sub>*a*</sub> : *μ*<sub>1</sub> &gt; *μ*<sub>2</sub>) to
    determine whether 8-cylinder cars get significantly lower mpg than
    6-cylinder cars. Make sure to *take a look at your data* to help
    you choose an appropriate alternative hypothesis.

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

### Exercise 4: linear regression

1.  Let's go back to a familiar question: does the weight of a car
    affect its mpg? Run this linear model and extract the coefficients.

Basic models 3: ANOVA
---------------------

Analysis of variance (ANOVA) is a statistical method used to test for
differences between means. ANOVAs differ from t-tests in that they
assess *general* differences between means; ANOVAs make inferences about
differences between groups by analyzing their variance.

Perhaps we wish to assess whether three types of music (heavy metal,
electronic, and jazz) differently affect partipants' scores on a
mathematics exam. The resulting data will have the following structure:

    music <- as.data.frame(cbind(runif(10, min = 50, max = 100), runif(10, min = 70, max = 100), runif(10, min = 80, max = 100)))
    names(music) <- c('metal', 'electronic', 'jazz')
    music

    ##       metal electronic     jazz
    ## 1  93.25043   71.15085 92.82447
    ## 2  53.40890   87.26717 99.82346
    ## 3  73.95846   94.51181 83.85269
    ## 4  67.53599   93.14720 99.43301
    ## 5  68.82013   73.14123 80.68360
    ## 6  80.21157   86.52828 86.76335
    ## 7  88.69327   86.01816 91.00523
    ## 8  86.71473   84.83712 83.93830
    ## 9  80.58739   78.65212 93.78819
    ## 10 75.92598   89.62554 87.79880

Here we have generated a dataset with three *treatments* (i.e., types of
music) which are applied to three samples with 10 individuals (or
*experimental units*). Here, the treatments (independent or explanatory
variables) are categorical, while the test scores we gathered (dependent
or response variables) are quantitative. \*\*ANOVAs can be used to test
for significant differences in the means of the dependent variable given
the different levels of the categorical independent variable.

Let's run an ANOVA to see whether music type genuinely affects
performance. In order to do so, we will need to create a categorical
variable indicating the type of music played for each group of
test-takers. We can do this easily with dplyr:

    musicdf <- bind_rows(transmute(music, score = metal, genre = 'metal'), transmute(music, score = electronic, genre='electronic'), transmute(music, score = jazz, genre='jazz'))

    simple.anova <- aov(score ~ genre, data = musicdf)
    summary(simple.anova)

    ##             Df Sum Sq Mean Sq F value Pr(>F)  
    ## genre        2  862.7   431.3   5.332 0.0112 *
    ## Residuals   27 2184.1    80.9                 
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

It appears that the genre of music does have an effect on performance
(that is, we can reject the null hypothesis
*H*<sub>0</sub> : *μ*<sub>*m**e**t**a**l*</sub> = *μ*<sub>*e**l**e**c**t**r**o**n**ic*</sub> = *μ*<sub>*j**a**zz*</sub>)!

**It is very important to note that ANOVA is a *collection* of
statistical models used to analyze differences between groups**; the
above example is a simple, one-way ANOVA (y ~ A), but ANOVAs can be used
to assess differences resulting from a variety of different experimental
designs. These include: 
* a randomized block design, where B is the
blocking factor: y ~ A + B 
* a two-way factorial design (i.e., includes
interaction effects): y ~ A + B + A:B, or y ~ A*B 
* a design where
explanatory variables are both categorical and continuous: y ~ A + x
(i.e., ANCOVA) 
Each of these 'types' of ANOVA utilize the R call
`aov()`--but, as you can imagine, there are many ways to run an ANOVA in
R! For a good overview of the many uses of ANOVA, see: . As always, **be
sure that your data are appropriate** before using this test.

### Exercise 5: ANOVA

1.  Run an ANOVA using the R `diamonds` dataset to test whether the
    color of a diamond affect its depth.
2.  Test whether the price of a diamond is affected by cut, color, and
    clarity.

Useful packages
----------------------

**By field:**
* Ecology: [vegan](https://phylodiversity.net/azanne/csfar/images/8/85/Vegan.pdf), [ade4](https://cran.r-project.org/web/packages/ade4/ade4.pdf), [mvabund](https://onlinelibrary.wiley.com/doi/10.1111/j.2041-210X.2012.00190.x/abstract)
* Population genetics: [genetics](https://cran.r-project.org/web/packages/genetics/genetics.pdf), [hwde](https://cran.r-project.org/web/packages/hwde/vignettes/hwde.pdf), [adegenet](http://adegenet.r-forge.r-project.org/)
* Phylogenetics: [ape](https://cran.r-project.org/web/packages/ape/ape.pdf), [phytools](https://onlinelibrary.wiley.com/doi/10.1111/j.2041-210X.2011.00169.x/abstract) (and [intro](http://www.phytools.org/eqg/Exercise_3.2/)), [stepwise](https://cran.r-project.org/web/packages/stepwise/stepwise.pdf)
* Evolutionary biology: [paleoTS](https://cran.r-project.org/web/packages/paleoTS/paleoTS.pdf), [RBrownie](https://onlinelibrary.wiley.com/doi/10.1111/j.2041-210X.2011.00112.x/abstract), [motmot](https://onlinelibrary.wiley.com/doi/10.1111/j.2041-210X.2011.00132.x/abstract)

**Further down the road:**
* For mixed-effects models: [lme4](https://cran.r-project.org/web/packages/lme4/lme4.pdf)
* For bayesian approaches: [RStan](https://google.com/amp/s/www.r-bloggers.com/r-and-bayesian-statistics/amp/)