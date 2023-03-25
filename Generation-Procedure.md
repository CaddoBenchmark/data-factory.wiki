# Generation Procedure

Generation of new `.caddo` file is simple. It consists of:

#### 🖊 Creation of configuration file

For more reusable and consistent file generation we provide all configuration via simple config file. Semantics of this file can be found [here](https://github.com/CaddoBenchmark/data-factory/wiki/Settings-file). Sample configuration file coudl look like this:

```yaml
data:
  settings_file:
    path: ../data_samples/settings.yaml
  input:
    path: dataset.csv
    separator: '$'
  extraction:
    function:
      path: extraction
  output:
    file:
      name: results
      separator: ','
  splitting:
    runs: 2
    folding:
      method: KFOLD
      number: 2
      seeds:
        from_list:
        from_file: ../data_samples/seeds.yaml
```

This file is always named `settings.yaml` and should be kept in this same directory as working directory.

#### 🍣 Supplying raw data to pack into `.caddo`

To create `.caddo` file there must be some source data. Perfectly they should be provided in `CSV` format - this is due to usage of `Pandas` library.
Field separator is not important as it can be set in configuration file. Sample data file can be found in this repository. Location of data is not important either as it could be set in configuration file.

#### 🏗️ Writing extraction function

To provide as generic as possible interface of data extraction we ask user to provide his own extraction function. More about extraction function could be found [here](https://github.com/CaddoBenchmark/data-factory/wiki/Extraction-function)

This function should be placed in working directory and have `.py` extension. Name and exact placement of this file could be set in configuration file. Example file is available in this repository and looks like this:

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

#### ♿️ Running `data-factory`


#### Install via pip

```
user@computer:~$ pip install caddo-data-factory
```

#### Run from command line
```
user@computer:~$ caddo_data_factory --confiuration {{path to configuration `.yaml` file}}
```
