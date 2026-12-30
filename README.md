# BullshitGenerator
forked from https://github.com/menzi11/BullshitGenerator

## Update
- modify to support multi-language
- Flexible architecture

For multilingual layout tests, check which strings come from [data.json](data.json) and which are added by the [generator](bsgen). Try one short topic in each target language and check punctuation and wrapping at the narrowest width you support. The checkout lists its dependencies in [requirement.txt](requirement.txt).

## Usage
### pip
`pip install bsgen`  
Then run
`bsgen`

### clone and run
From the repository root, run `python3 bsgen/generate.py`.
