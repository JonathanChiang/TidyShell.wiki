[Create A Python REPL](https://www.youtube.com/watch?v=uSmOry4PY0Q)

https://yihui.name/knitr/options/#cache

[R In Python](https://community.alteryx.com/t5/Data-Science-Blog/RPy2-Combining-the-Power-of-R-Python-for-Data-Science/ba-p/138432)

[Python In R](https://rstudio.github.io/reticulate/reference/repl_python.html)

[Python and R bridge](https://code.likeagirl.io/walking-the-python-r-bridge-66b63bab0fbd)

[Zeromq numpy serialization](https://pyzmq.readthedocs.io/en/latest/serialization.html)

conduit <<- reticulate::import("conduit_py", delay_load = TRUE)

* Build TidyShell REPL to connect R and Python: Will have a conduit for passing objects (first dictionaries and dataframes) between the languages.

* Build Atom-based IDE on top of TidyShell

* Objects with metadata: For example if I create a dictionary in python, like you have. When I call that dictionary in R, there will be an additional entry in the dictionary, which is the code and object history as a separate key/value.

* Object conduit: Common options are csv, json, hdf5, parquet, and feather

* reticulate can take care of a number of things: mostly passing data structures around. For models sklearn ones work well with: 1) creating model in Python,saving, and then loading in R, 2) Creating model in Python and then accessing in R, 3) Creating model in Python with data from R and then accessing in R, 4) Transferring model object from Py to R and then creating in R, 5) Creating Python model completely in R.

Notes

```
import json

with open("test.json", 'w') as f:
    json.dump(sample, f) 
library(jsonlite)

sample = jsonlite::fromJSON("test.json") 
R to Python:

library(jsonlite)
library(readr)

jsonlite::write_json(sample, "test2.json")
with open("test2.json", 'r') as f:
    sample2 = json.load(f)
```