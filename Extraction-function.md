# Extraction function

To provide extraction capabilities user has to implement *extraction function*. This function is responsible for transforming raw data set (probably in `.csv` format) into Caddo campatible Pandas Dataframe.

#### File semantics

Name of file is not important, as it could be set via configuration file. Caddo Data Factory will look-up this file to find single function named `extract`. Inside of this file could be more functions, however only one named extract.

#### Function Semantics

As mentioned extraction function should be named `extract`. This function should accept one argument, which is Pandas Dataframe, containing raw data already read from source file. Also this function should return one object, namely Pandas Dataframe. This object will be serialized into `csv` file and saved into `.caddo` file, so keep in mind to choose separators in output file wisely.

### Example

```python
import numpy as np
import pandas as pd

def extract(dataset):
    keywords = ['"', "sql", "statement", "select", "insert", "delete", "update", "drop", "execute"]
    columns = ['x__"', "x__sql", "x__statement", "x__select", "x__insert", "x__delete", "x__update",
               "x__drop", "x__execute"]
    result = []
    indexes = []
    index = 0
    for x in dataset["contents"].astype('str'):
        result.append(np.array([1 if keyword in x else 0 for keyword in keywords]))
        indexes.append(index)
        index += 1

    data_frame = pd.DataFrame(data=result, columns=columns)
    data_frame["y__class_value"] = dataset["class_value"]
    data_frame["idx"] = indexes
    return data_frame
```