# Settings file

For providing more persistent metadata of each `.caddo` file we store settings in separate file. This file should be provided in working directory of your project.

Sample file could be found in repository.

## Semantics

`data.settings_file.path` - path of settings file (`.yaml`), is needed during .caddo file creation. default path is: `settings.yaml`
 
`data.input.path` - path of input data to process (preferably `.csv`)

`data.input.separator` - separator used in `.csv` file

`data.extraction.function.path` - function containing extraction and processing logic

`data.output.file.name` - name of produced file (no extension)

`data.output.file.separator` - separator to use in generated file

`data.output.splitting.runs` - number of datasets to generate

`data.output.splitting.folding.method` - method of folding

`data.output.splitting.folding.number` - number of folds in generated dataset

`data.output.splitting.folding.seeds.auto_generate` - with this option set to True, seed will be auto generated and saved in result `.caddo` file - in that case, seeds provided by the user will not be read by the program

`data.output.splitting.folding.seeds.from_list` - seeds used to generate folds (exclusive with `from_file` option)

`data.output.splitting.folding.seeds.from_file` - file with seeds used to generate folds (exclusive with `from_list` option)

#### Notice on directory separators
Pleas remember python use dot (`.`) instead of slash ('/') to denote separator