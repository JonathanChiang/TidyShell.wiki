## High Level Goals

* Build TidyShell REPL to connect R and Python: The conduit will allow objects to pass between the two.

* Build Atom-based IDE on top of TidyShell

## Stretch Goals

* Objects with metadata: Attach an object's history to it that can be accessed when it is transferred to another language. 

* Access objects from either an R or Python process when both are running.

## Resources

ZeroMQ as a dependency for a REPL

https://github.com/prompt-toolkit/python-prompt-toolkit

https://stackoverflow.com/questions/4458701/how-to-get-the-list-of-all-initialized-objects-and-function-definitions-alive-in

https://bitbucket.org/rpy2/rpy2/issues/533/running-rpy2-gives-me-the-error

https://rpy2.readthedocs.io/en/version_2.8.x/rinterface.html

[Zeromq numpy serialization](https://pyzmq.readthedocs.io/en/latest/serialization.html)

Transferring objects between R and Python: Common options are csv, json, hdf5, parquet, and feather

reticulate can take care of a number of things - mostly passing data structures around. Tests for transfer of models:

* creating model in X, writing to disk, and then loading in Y

* Creating model in X and then accessing in Y

* Creating model in X with data from Y and then accessing in Y

* Transferring model object from X to Y and then creating in Y

* Creating X model completely in Y.

## GUI

zmq protocol

https://opensource.com/article/19/4/interprocess-communication-linux-networking

https://python-prompt-toolkit.readthedocs.io/en/master/pages/tutorials/repl.html

https://github.com/litxio/ptghci

https://github.com/randy3k/radian

https://github.com/JaDogg/expressPython
 
[Create A Python REPL](https://www.youtube.com/watch?v=uSmOry4PY0Q)

https://github.blog/2016-08-19-building-your-first-atom-plugin/

## Notes

```
conduit <- reticulate::import("conduit_py", delay_load = TRUE)
```

Dictionary Transfer

```
# py2r
import json

with open("test.json", 'w') as f:
    json.dump(sample, f) 

library(jsonlite)
sample = jsonlite::fromJSON("test.json") 

# r2py

library(jsonlite)
library(readr)

jsonlite::write_json(sample, "test2.json")
with open("test2.json", 'r') as f:
    sample2 = json.load(f)
```

Manual Model Transfer

```
import json 
import numpy as np
import pandas as pd
from sklearn.linear_model import LinearRegression

model_create = {
    "lin_reg": LinearRegression()
             }

model_predict = {     
     # Linear Regression assumes the intercept is the first item in either a row or column vector
    "lin_reg": lambda x, y: np.matmul(np.hstack((np.ones((x.shape[0], 1)), 
                                                          x.values)), y.weights.values)
             }
             
def get_weights(model, features):

    df_params = pd.DataFrame(np.concatenate((model.intercept_, model.coef_[0])), 
                                              columns = ['weights'])
    df_params["features"] = ['intercept'] + list(features)
    df_params = df_params.iloc[:, [1, 0]]


def predict_from_params(df, params, model = "lin_reg"):
    
    predictions = model_dict[model](df, params)
    
    return(predictions)
    
def train(X, y, model = "lin_reg"):
   
    mdl = model_create[model]
    mdl.fit(X, y)
    df_params = get_weights(mdl, X.columns)
    
    return(df_params)

if __name__=="__main__":
    pass
```

```
library(tidyverse)
library(reticulate)

predict_from_params <- function(df, params){

  mat <- df %>%
    add_column(intercept_col = 1, .before = 1) %>%
    as.matrix()

  # params[,-1] removes the column with the feature names
  predictions <- mat %*% as.matrix(params[,-1])

  return(predictions)

}

mdl <- lm(Petal.Width ~  Petal.Length + Sepal.Width + Sepal.Length, data = iris)

mdl_params <- broom::tidy(mdl) %>%
  select(term, estimate) %>%
  rename(features = term, weights = estimate)

predict_from_params(iris[1:2,1:3], mdl_params)
```