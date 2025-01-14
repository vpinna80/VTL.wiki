Data Environments are containers of data that the VTL E&E knows how to work with. The environments that are available out-of-the-box are:

* **The R Environment**
* **The CSV Environment**
* **The SDMX Environment**
* **The Spark Environment**

Furthermore, the **In-Memory Environment** exists and it is used by the engine to keep transformation steps results.

# The R Environment
If you are working with the VTL E&E inside an R session (i.e. using the RVTL package), the engine will be able to use the data.frames that are stored in the R Global Environment **by default**. This environment can be used in two different ways:

1. **Standalone:** the data.frames are seamleassly available in the transformations, provided that they contain an attribute named **identifiers** that lists the dataset identifier components and an attribute names **measures** that lists the measure components. In the standalone mode the dataframe variables (the VTL components) can be of type: **Integer**, **String**, **Numeric**, **Boolean** and **Date**. Domains (codelists) are not supported.
2. **Metadata first:** in this case the data.frames have to listed in the metadata _JSON repository_ (see section on metadata repositories for details). There are no limitations on the data types.

### Standalone R env Example 

Open RStudio and load the RVTL package. The create a data.frame as in the following code:

```
library(RVTL)
ds1=data.frame(l=letters,                                     #string component
               n=as.integer(1:length(letters)),               #integercomponent
               m=rnorm(n = length(letters), mean = 0),        #numeric component
               b=rnorm(n = length(letters), mean = 0) >0,     #boolean component
               d=as.Date('2020-01-01') + 1:length(letters))   #date component
attr(ds1, 'identifiers') <- c('l', 'n')
attr(ds1, 'measures') <- c('m')
```

Now you can launch vtlStudio and use the editor to write a transformation that uses the **ds1** dataset as input as in the following example:

```
ds2:=ds1;
ds3:=ds1+ds2;
```

Just compile the transformation and check the output in the Dataset, Structure and Graph explorers.

# The CSV Environment
The CSV environment offers users the possibility to use, for their transformations, very simple csv files that are stored in a local directory. This environment works tightly coupled to the _JSON repository_ (see the wiki section dedicated to metadata repositories for details).

The CSV environment is not available by default: you have to explicitly enable it in the _Engine Settings_ panel, by moving its label from the _Available_ to the _Active_ box. 

![immagine](https://github.com/user-attachments/assets/f9b0f9a2-1ff9-4b0e-822c-10da3d555382)

Once enabled, the environment directory must be configured in the _Environment Properties_ box. Select the environment from the choice list and write the directory where your csv files are stored.

To enable the JSON repository containing all the structural information about the csv datasets, select it in the _Metadata Repository_ choice list and set the URL to the json file.


# The SDMX Environment
TODO

# The Spark Environment
TODO