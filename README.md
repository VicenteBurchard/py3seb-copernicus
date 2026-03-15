# py3SEB copernicus notebook

Digital *Jupyter notebook* demonstrating the use of Copernicus data (e.g. Sentinel-2 and Sentine-3)
to run the 3SEB model. 

Most of essential functions used in the notebook were developed and taken from the [Sen-ET-OpenEO-toolbox](https://github.com/DHI/Sen-ET-OpenEO-toolbox/)

## Installation

You should have these programs installed:

* Python and/or [Anaconda](https://www.anaconda.com/download/success). 
* [Git](https://git-scm.com/downloads)
* [QGIS](https://qgis.org/en/site/forusers/download.html) (not necessary but recommended to visualize outputs)

We need to install all the library requisites for this tutorial included in [environment.yml](./environment.yml) 

Install the requirements either with conda/mamba:

`mamba env create -f environment.yml`

or

`conda env create -f environment.yml`

In order to execute this notebook, you will need to register in the [**Copernicus Data Space Ecosystem (CSDE)**](https://dataspace.copernicus.eu/) to process Sentinel-2 and Sentinel-3 imagery.

Along with this, to acquire ERA-5 weather data you should first register to the Copernicus' [**Climate Data Store**](https://cds.climate.copernicus.eu/user/register)
and [Atmospheric Data Store](https://ads.atmosphere.copernicus.eu/user/register) systems.

Once registered, follow the steps in the [**CDS User Guide**](https://cds.climate.copernicus.eu/how-to-api) where you will get a personal URL and KEY for both CDS and ADS.

You will then need to create a ```.adsapirc``` and a ```.cdsapirc``` file with the API key like this:

``` bash
.adsapirc
url: https://ads.atmosphere.copernicus.eu/api
key: <api_key>
```
and
```` bash
.cdsapirc
url: https://cds.climate.copernicus.eu/api
key: <api_key>
```

Examples files are provided in./.adsapirc_example and ./cdsapirc_example.



## Run the interactive notebook
Run the following command to initialize the notebook:

`jupyter lab Copernicus_TSEB_3SEB.ipynb`


## Contents

The general workflow to run TSEB/3SEB using Sentinel imagery from the Copernicus program is depicted below. 

The main processing steps are:
1. Acquring and pre-processing Sentinel-2 and Sentinel-3 imagery from the [**CDSE**](https://dataspace.copernicus.eu/)
2. Performing TIR sharpening on Sentinel-3 LST (1km ->20m) using [**pyDMS**](https://github.com/radosuav/pyDMS)
3. Estimating biophysical variables (e.g. LAI) from RTM inversion using [**pypro4sail**](https://github.com/hectornieto/pypro4sail)
4. Retrieving ancillary vegetation parameters per plant functional type based on global land cover map.
5. Acquiring and pre-processing ERA-5 reanalysis meteo data using [**meteo_utils**](https://github.com/hectornieto/meteo_utils)
6. Running TSEB and 3SEB using [**pyTSEB**](https://github.com/hectornieto/pyTSEB) and [**py3SEB**](https://github.com/VicenteBurchard/py3SEB), respectively 

## License
Creative Commons Attribution-ShareAlike 4.0 International.

This work is licensed under Attribution-ShareAlike 4.0 International. To view a copy of this license, visit http://creativecommons.org/licenses/by-sa/4.0/

This license requires that reusers give credit to the creator. It allows reusers to distribute, remix, adapt, and build upon the material in any medium or format, even for commercial purposes. If others remix, adapt, or build upon the material, they must license the modified material under identical terms.

  - BY: Credit must be given to you, the creator.
  - SA: Adaptations must be shared under the same terms. 
  



