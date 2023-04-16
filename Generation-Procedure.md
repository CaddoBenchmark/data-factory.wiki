# Generation Procedure

Generation of new `.caddo` file is simple. It consists of:

#### 🖊 Creation of configuration file

For more reusable and consistent file generation we provide all configuration via simple config file. Semantics of this file can be found [here](https://github.com/CaddoBenchmark/data-factory/wiki/Settings-file). Sample configuration file could look like this:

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

By default this file is named `settings.yaml` and should be kept in this same directory as working directory. So if you want to run program without any additional configuration flags, then make sure that you put this file in working directory. You can change the name of file and the whole path and the execute run command with additional flag `--configuration {{path_to_settings_file}}`.

### Explanation of each field: 
`settings_file.path` - the same path which was given with `--configuration` flag (or `settings.yaml` if deafult options were used). Is needed for creating of `.caddo` file and its validating

`input.path` - the path to the input data, data file can have any name but needs to be .csv format

`input.separator` - separator used in input data

`extraction.function.path` - name of python file which contains the `extract` function, it has to be in the working directory and it is because of dynamic functions import limitations

`output.file.name` - name for `.csv` file that will be in result after extraction process

`output.file.separator` - separator used in output file

`splitting.runs` - number of datasets to generate

`splitting.folding.method` - method of folding (currently only option is `KFOLD` or `SKFOLD`

`splitting.folding.number` - number of fold generated in in dataset

`splitting.folding.seeds.from_list` - use only if you want to put the seeds by hand, if not then leave this field empty

`splitting.folding.seeds.from_file` - use only if you want to upload seeds from `.yaml` file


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
user@computer:~$ python -m caddo_data_factory 
```

#### Avaiable flags:
```
--configuration {{path_to_settings_file}}
```
