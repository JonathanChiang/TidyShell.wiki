[Create A Python REPL](https://www.youtube.com/watch?v=uSmOry4PY0Q)

https://yihui.name/knitr/options/#cache

[R In Python](https://community.alteryx.com/t5/Data-Science-Blog/RPy2-Combining-the-Power-of-R-Python-for-Data-Science/ba-p/138432)

[Python In R](https://rstudio.github.io/reticulate/reference/repl_python.html)

[Python and R bridge](https://code.likeagirl.io/walking-the-python-r-bridge-66b63bab0fbd)

[Zeromq numpy serialization](https://pyzmq.readthedocs.io/en/latest/serialization.html)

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