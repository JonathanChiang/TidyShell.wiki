## Overview

This is the outline of an inter-operable Python and R workflow built on the radian console and the reticulate and rchitect packages. reticulate allows for accessing Python from R while rchitect facilitates accessing R from Python. 

Before using radian ensure that Python (3) and R are installed on your machine. Also install [radian](https://github.com/randy3k/radian), [rchitect](https://github.com/randy3k/rchitect), [reticulate](https://github.com/rstudio/reticulate), the tidyverse R library and the numpy, pandas, and scikit-learn libraries for Python.

When you're done open a terminal, type *radian*, and press *Enter* to enter the radian shell. The interface begins with `r$>`.

```
> radian
r$>
```

Let's start with a simple example: building a regression model on the iris data set.

```
r$> df = iris
r$> mdl = lm(Petal.Width ~ ., data = df) 
```

To enter Python mode press `Ctrl + ~`. The terminal will now begin with `>>>`. Then import rchitect as rc as well as numpy and pandas. 

The `r` from reticulate gives Python access to some R objects. `r.df` contains the copy of the iris data set used to create the mdl. However, calling `r.mdl` with throw an error. That's where rchitect comes in. `rc.reval("mdl") will print out information about the model object. For simplicity's sake, let's only access R objects using rchitect. We can add both the data and the model by using rc.reval. Finally, we can make predictions using rchitect's rcall function to call R's predict method.

```
r$>
>>> import rchitect as r
>>> import numpy as np
>>> import pandas as pd
>>> df_py = rc.reval("df")
>>> mdl_py = rc.reval("mdl")
>>> preds = rc.rcall("predict", mdl_py, df_py)
```
The type of df_py or mdl_py is a special rchitect class called RObject. They can be converted to Python objects (ordered dictionaries) by using rchitect's rcopy function. The robject function does the opposite. This doesn't work as one would hope for model objects. An R model converted to Python and then back to R would just be a list. 


