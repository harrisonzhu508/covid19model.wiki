Welcome to the `covid19model` wiki!

## TODO List

We are currently scaling the upstream model into a higher resolution model that looks at responses (deaths) at county/state level. To do so, we need to collect data for the following:
- Death data aggregated at county/state level in the USA, UK and 10 other European countries indicated in the original [report](https://www.imperial.ac.uk/media/imperial-college/medicine/mrc-gida/2020-03-30-COVID19-Report-13.pdf).
- Age pyramid date (e.g. 0-9, 10-20...) aggregated at county/state level
- Any alternative datasets that are good features ! e.g. population pixelwise, mobility data pixelwise etc...
- We have `scripts/Makefile` as a directives file containing instructions to execute command to download and process the dataset. Some examples are made with the UK data already, please do have a look and try something similar.

## Contents

- [Data gathering](https://github.com/harrisonzhu508/covid19model/wiki/Data-gathering)
- [Methods](https://github.com/harrisonzhu508/covid19model/wiki/Methods)