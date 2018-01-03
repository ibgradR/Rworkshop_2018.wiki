# Plotting in base R

See the file Rworkshop2018_basicRplot.pdf for the R code and figure output.

The basic plotting function is `plot()`, which takes a formula `plot(y ~ x)` or explicit definitions of the x and y axis `plot(x= , y= )`. The inputs can be vectors or columns in a data frame. If columns in a data frame, then the data frame must also be defined, `plot(y ~ x, data= ?)` or `plot(dataframe$y ~ dataframe$x)`. Let's make some plots with `CO2` data frame, which shows different CO2 uptake rates for plants.

```{R}
head(CO2)
```

```{R}

#  Plot of uptake vs. CO2 concentration

# plot(CO2$uptake ~ CO2$conc)
# or
plot(uptake ~ conc, data= CO2)

# Add color, labels, and legend
plot(uptake ~ conc, data= CO2,
     col= Treatment,
     xlab= "CO2 Concentration",
     ylab= "CO2 Uptake")
legend("topleft", legend= levels(CO2$Treatment), pch= 1, col= c("black", "red"))


#  Add lines to the points
plot(uptake ~ conc, data= CO2,
     col= Treatment,
     xlab= "CO2 Concentration",
     ylab= "CO2 Uptake")
legend("topleft", legend= levels(CO2$Treatment), pch= 1, col= c("black", "red"))
lines(uptake ~ conc, data= CO2,
      col= Treatment)
```

##  Boxplots

```{R}
# Iris data sets includes sepal and petal length for 3 different species of Iris
head(iris)

# A boxplot of the same data
boxplot(Sepal.Length ~ Species, data= iris,
        ylab= "Sepal Length (cm)")

# Customize colors
boxplot(Sepal.Length ~ Species, data= iris,
        col= c("green", "blue", "red"),        
        ylab= "Sepal Length (cm)")

```

## Histograms

Histograms are created with the `hist()` function. The argument `breaks` specifies how many bins the data will be aggregated into.


```{R}
# Duration of eruptions (min) and waiting time between eruptions (min)
# for Old Faithful geyser in Yellowstone National Park
head(faithful)

hist(faithful$eruptions) # default breaks
hist(faithful$eruptions, breaks= 40)

```


## Plotting pairwise combinations of variables

The `pairs` command can be helpful when looking for patterns among variables. This is especially helpful when looking for correlation among explanatory variables in a statistical model.


```{R}
## Using the iris data set again
pairs(iris)

```

##  Using plot with different R objects

More complex objects can also be plotted using `plot` and many package developers will use `plot` to work with different R objects.


### Statistical models
We can make a linear regression of our eruptions vs. waiting. Using `plot` on the statistical model automatically generates 4 plots to help evaluation of the model

```{R}
lm.faith <- lm(eruptions ~ waiting, data= faithful)
lm.faith

plot(lm.faith)
```

We can use abline to add the regression line to our scatterplot
```{R}
plot(eruptions ~ waiting, data= faithful)
abline(lm.faith)
```


### Phylogenetic Trees
```{R}
# install.packages("ape")
library(ape)

data(bird.orders)
plot(bird.orders)

```


   
