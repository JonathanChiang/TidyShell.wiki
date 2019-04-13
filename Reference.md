## High Level Goals

* Build TidyShell REPL to connect R and Python: Will have a conduit for passing objects (first dictionaries and dataframes) between the languages.

* Build Atom-based IDE on top of TidyShell

* Objects with metadata: For example if I create a dictionary in python, like you have. When I call that dictionary in R, there will be an additional entry in the dictionary, which is the code and object history as a separate key/value.

* Object conduit: Common options are csv, json, hdf5, parquet, and feather

conduit <- reticulate::import("conduit_py", delay_load = TRUE)

[Create A Python REPL](https://www.youtube.com/watch?v=uSmOry4PY0Q)

https://stackoverflow.com/questions/4458701/how-to-get-the-list-of-all-initialized-objects-and-function-definitions-alive-in

https://bitbucket.org/rpy2/rpy2/issues/533/running-rpy2-gives-me-the-error

https://github.com/randy3k/radian

https://rpy2.readthedocs.io/en/version_2.8.x/rinterface.html

[Zeromq numpy serialization](https://pyzmq.readthedocs.io/en/latest/serialization.html)

* reticulate can take care of a number of things: mostly passing data structures around. For models sklearn ones work well with: 1) creating model in Python,saving, and then loading in R, 2) Creating model in Python and then accessing in R, 3) Creating model in Python with data from R and then accessing in R, 4) Transferring model object from Py to R and then creating in R, 5) Creating Python model completely in R.

Notes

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