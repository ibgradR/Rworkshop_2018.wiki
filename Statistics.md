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
3. Does the data demonstrate heteroskedasticity (i.e., is the variation unequal across the range of
values of a given variable)? 
4. Should I make any transformations? 
5. What kinds of broader questions can I ask with this data?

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

    # compute new columns with dataset names to facilitate plotting; plot datasets by group and wrap into single pretty plot
    list(
      transmute(anscombe, x=x1, y=y1, dataset='1'),
      transmute(anscombe, x=x2, y=y2, dataset='2'),
      transmute(anscombe, x=x3, y=y3, dataset='3'),
      transmute(anscombe, x=x4, y=y4, dataset='4')
    ) %>%
      bind_rows() %>%
      ggplot(aes(x, y)) + geom_point(aes(fill = dataset), size = 3, pch = 21) + facet_wrap(~ dataset)

![](https://github.com/ibgradR/Rworkshop_2018/blob/wiki_files/anscombe.png)

When we visually assess the data, we see that the summary statistics
have led us astray--while each dataset has the same mean, variance, and
regression line, the *structure* of each dataset is wildly different.

Basic questions in statisics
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

2.  Is my data normal?

The normal (or Gaussian) distribution is the basic model distribution in
statistics. It's so basic, in fact, that R has a specific function that
we can use to generate random data that follow a normal distribution:

    hist(rnorm(1000))

![](https://github.com/ibgradR/Rworkshop_2018/blob/wiki_files/Rnorm_example.png)

A normal distribution is simply a continuous probability disbribution
with a mean of 0 and a standard deviation of 1. The majority of basic
statistical tests **assume that the data you are using follows a normal
distribution**.