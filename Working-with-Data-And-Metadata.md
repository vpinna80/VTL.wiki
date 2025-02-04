Data Environments and Metadata Repositories are containers of data and metadata that the VTL E&E knows how to work with. Data environments often need to be coupled to a metadata repository to work (VTL is a metadata drive language), but in some cases they can work in a standalone way.

The data environments that are available out-of-the-box are:

* **The R Environment:** it manages data.frames contained in the R Global Environment (available only if the engine is launched from R). This environment can work in a standalone way or paired to a JSON metadata repository.
* **The CSV Environment:** it manages CSV files contained in a specific directory. It must be paired to a JSON metadata repository.
* **The SDMX Environment:** it is a URL pointing to an SDMX REST web service. It must be paired to an SDMX metadata repository.
* **The Spark Environment:** it manages datasets contained in a spark local or remote installation. Refer to the Spark section of this wiki for details.

The metadata repositories that are available out-of-the-box are:

* **The JSON Repository:** it's a json file that contains all structural information about datasets. It must be compiled according to the [guidelines](https://github.com/sdmx-twg/vtl/blob/master/Guidelines.md) that have been agreed by the VTL community
* **The SDMX Repository:** it is a URL pointing to an SDMX REST web service.
* **The SDMX & JSON combined Repository:** it's a combination of the two repository types, useful to exploit the rich metadata contained in an SDMX provider plus the flexibility of the json repo.

Furthermore, the **In-Memory Environment** and **In-Memory Repository** exist and they are used by the engine to store the transformation steps results (final and intermediate).

***

# The R Environment
If you are working with the VTL E&E inside an R session (i.e. using the RVTL package), the engine will be able to use the data.frames that are stored in the R Global Environment **by default**. This environment can be used in two different ways:

1. **Standalone:** the data.frames are seamleassly available in the transformations, provided that they contain an attribute named **identifiers** that lists the dataset identifier components and an attribute names **measures** that lists the measure components. In the standalone mode the dataframe variables (the VTL components) can be of type: **Integer**, **String**, **Numeric**, **Boolean** and **Date**. Domains (codelists) are not supported.

2. **Coupled with the JSON metadata repository:** in this case the data.frames have to listed in the metadata _JSON repository_ (see section on metadata repositories for details). There are no limitations on the data types.

### Standalone R env Example 

Open RStudio and load the RVTL package. The create a data.frame as in the following code:

```
library(RVTL)
ds_1=data.frame(l=letters,                                    #string component
               n=as.integer(1:length(letters)),               #integercomponent
               m=rnorm(n = length(letters), mean = 0),        #numeric component
               b=rnorm(n = length(letters), mean = 0) >0,     #boolean component
               d=as.Date('2020-01-01') + 1:length(letters))   #date component
attr(ds_1, 'identifiers') <- c('l', 'n')                      #this attribute tells the VTL engine what components have to be considered identifiers
attr(ds_1, 'measures') <- c('m')                              #this attribute tells the VTL engine what components have to be considered measures
```

Now you can launch vtlStudio and use the editor to write a transformation that uses the **ds1** dataset as input as in the following example:

```
ds_2:=ds_1;
ds_3:=ds_1 + ds_2;
```

Just compile the transformation and check the output in the Dataset, Structure and Graph explorers.

### R env with JSON metadata Example 
In RStudio create a simple data.frame. In this case there is no need to specify the _identifiers_ and _measures_ attributes.

```
library(RVTL)
ds_1=data.frame(Id_1=c(10L, 10L, 11L, 11L),                                     
               Id_2 = c('A', 'B', 'A', 'B'),
               Me_1 = c(5L, 2L, 3L, 4L),        
               Me_2 = c(5.0, 10.5, 12.2, 20.3)) 
```

To enable the JSON repository containing all the structural information about the CSV datasets, select it in the _Metadata Repository_ choice list and set the URL to the json file (note the forward slashes and the _file:///_ start). 

![immagine](https://github.com/user-attachments/assets/b3cb64b4-509d-49cc-87ac-a976faf3d6e8)

The information about the structure of the dataset will be retrieved from this repository. This is an example of a json file:

**ex_1.json**
```
{
  "datasets": [
    {
      "name": "ds_1",
      "structure": "DS_1"
    }
  ],
  "structures": [
    {
      "name": "DS_1",
      "components": [
        {
          "name": "Id_1",
          "role": "Identifier"
        },
        {
          "name": "Id_2",
          "role": "Identifier"
        },
        {
          "name": "Me_1",
          "role": "Measure"
        },
        {
          "name": "Me_2",
          "role": "Measure"
        }
      ]
    }
  ],
  "variables": [
    {
      "name": "Id_1",
      "domain": "integer"
    },
    {
      "name": "Id_2",
      "domain": "string"
    },
    {
      "name": "Me_1",
      "domain": "integer"
    },
    {
      "name": "Me_2",
      "domain": "number"
    }
  ]
}
```
In the editor write a simple transformation that uses **ds_1** as input:

```
ds_2:=ds_1;
ds_3:=ds_1 + ds_2;
```

Just compile the transformation and check the output in the Dataset, Structure and Graph explorers.

# The CSV Environment
The CSV environment offers users the possibility to deal, for their transformations, with very simple CSV files that are stored in a local directory. This environment works tightly coupled to the _JSON repository_ (see the wiki section dedicated to metadata repositories for details).

### CSV Env Example
The CSV environment is not available by default: you have to explicitly enable it in the _Engine Settings_ panel, by moving its label from the _Available_ to the _Active_ box. 

![immagine](https://github.com/user-attachments/assets/f9b0f9a2-1ff9-4b0e-822c-10da3d555382)

Once enabled, the environment directory must be configured in the _Environment Properties_ box. Select the environment from the choice list and write the directory where your CSV files are stored (note the back slashes).

![immagine](https://github.com/user-attachments/assets/4029e583-980a-431a-a235-431adb317286)

To enable the JSON repository containing all the structural information about the CSV datasets, select it in the _Metadata Repository_ choice list and set the URL to the json file (note the forward slashes and the _file:///_ start).

![immagine](https://github.com/user-attachments/assets/b3cb64b4-509d-49cc-87ac-a976faf3d6e8)

Now you can write a transformation that uses the names of the CSV files as datasets. As an example, you can use the following CSVs and json file (just copy them into the direcories you configure in your engine):

**ds_1.csv**
```
Id_1,Id_2,Me_1,Me_2
10,A,5,5.0
10,B,2,10.5
11,A,3,12.2
11,B,4,20.3
```

**ex_1.json**
```
{
  "datasets": [
    {
      "name": "ds_1",
      "structure": "DS_1",
      "source": "csv:ds_1.csv"
    }
  ],
  "structures": [
    {
      "name": "DS_1",
      "components": [
        {
          "name": "Id_1",
          "role": "Identifier"
        },
        {
          "name": "Id_2",
          "role": "Identifier"
        },
        {
          "name": "Me_1",
          "role": "Measure"
        },
        {
          "name": "Me_2",
          "role": "Measure"
        }
      ]
    }
  ],
  "variables": [
    {
      "name": "Id_1",
      "domain": "integer"
    },
    {
      "name": "Id_2",
      "domain": "string"
    },
    {
      "name": "Me_1",
      "domain": "integer"
    },
    {
      "name": "Me_2",
      "domain": "number"
    }
  ]
}
```

The transformation could be:

```
ds_2 := ds_1;
ds_3 := ds_1 + ds_2;
```

Just compile the transformation and check the output in the Dataset, Structure and Graph explorers.

# The SDMX Environment
The SDMX Environment and Repository make it possible to use data and metadata coming from an SDMX REST provider. Data and metadata can be configured to use different providers.

### SDMX Env example
The SDMX environment is not available by default: you have to explicitly enable it in the Engine Settings panel, by moving its label from the Available to the Active box.

![immagine](https://github.com/user-attachments/assets/04f1f119-ecff-45e5-82b8-8c076c273507)

Once enabled, the SDMX **data** provider URL must be configured in the Environment Properties box. Select the environment from the choice list and write the URL

![immagine](https://github.com/user-attachments/assets/805dedb9-e8b1-45dc-91c6-27d05905314e)

To enable the SDMX repository containing all the structural information, select it in the Metadata Repository choice list and set the URL to SDMX **metadata** provider. 

![immagine](https://github.com/user-attachments/assets/13e350c0-dea9-4c5e-9446-d85611839d52)

> In this example we use the BIS public SDMX provider (https://stats.bis.org/api/v1). Always remember to **configure the proxy** in the _Network Settings_ panel, if needed.

A simple example transformation using the italian effective exchange rates from the BIS could be:

```
ds:='BIS:WS_EER(1.0)/D.N.B.IT';
```
Just compile the transformation and check the output in the Dataset, Structure and Graph explorers. 

# JSON and SDMX mix
The JSON and SDMX repositories can be used together to leverage the power of SDMX metadata associating it with local data. In the following examples we'll show hot to configure the engine to work CSV and R data. 

### R data with SDMX codelists
In this example we will use the **CL_FREQ** codelist that is available in the **BIS public SDMX web service** (https://stats.bis.org/api/v1) as a domain for one of the variables of a data.frame that resides in the **R Global Environment**.

In R, create a data.frame as in the following snippet

```
library(RVTL)
ds_1=data.frame(Id_1=c(10L, 10L, 11L, 11L),                                     
               Id_2 = c('A', 'M', 'A', 'M'),
               Me_1 = c(5L, 2L, 3L, 4L),        
               Me_2 = c(5.0, 10.5, 12.2, 20.3)) 
```

The R environment must be enabled

![immagine](https://github.com/user-attachments/assets/07216f66-d983-4dec-8583-7d7f8721bc50)

The combined SDMX and JSON repositories must be configured

![immagine](https://github.com/user-attachments/assets/f749aa9e-fe60-4c3e-8cb7-6d788f137895)

This is the content of the metadata json file (note the **CL_FREQ** type for **id_2** identifier)

```
{
  "datasets": [
    {
      "name": "ds_1",
      "structure": "DS_1"
    }
  ],
  "structures": [
    {
      "name": "DS_1",
      "components": [
        {
          "name": "Id_1",
          "role": "Identifier"
        },
        {
          "name": "Id_2",
          "role": "Identifier"
        },
        {
          "name": "Me_1",
          "role": "Measure"
        },
        {
          "name": "Me_2",
          "role": "Measure"
        }
      ]
    }
  ],
  "variables": [
    {
      "name": "Id_1",
      "domain": "integer"
    },
    {
      "name": "Id_2",
      "domain": "BIS:CL_FREQ(1.0)"
    },
    {
      "name": "Me_1",
      "domain": "integer"
    },
    {
      "name": "Me_2",
      "domain": "number"
    }
  ]
}
```

In the VTL Studio Editor, you can type this simple transformation

`ds := ds_1;`

and check the results. You will notice that in the structure explorer, the **id_2** column is correctly defined as an identifier and its domain is **BIS:CL_FREQ(1.0):string**

![immagine](https://github.com/user-attachments/assets/6e853a52-0636-49c3-9f05-8729c5386dc1)

> A similar test can be done using data from the CSV environment

### CSV data with SDMX DSD
In this example we will use the **BIS_EER** data structure definition (DSD) that is available in the **BIS public SDMX web service** (https://stats.bis.org/api/v1) as a structure for data defined in the CSV environment.

The CSV environment must be enabled

![immagine](https://github.com/user-attachments/assets/b72b826c-9f1b-4496-9ecf-8b47e718d8b5)

The combined SDMX and JSON repositories must be configured

![immagine](https://github.com/user-attachments/assets/33973942-4e05-49f9-9a0e-1f0a7f346c3f)

This time the JSON metadata contents are quite simple

```
{
  "datasets": [
    {
      "name": "ds_2",
      "structure": "BIS:BIS_EER(1.0)"
    }
  ]
}
```

This is the CSV that can be made available in the environment

```
TIME_PERIOD,OBS_VALUE,FREQ,EER_TYPE,EER_BASKET,REF_AREA
1996-04-11,82.62,D,N,B,IT
1996-04-12,82.63,D,N,B,IT
1996-04-13,NA,D,N,B,IT
1996-04-14,NA,D,N,B,IT
1996-04-15,82.76,D,N,B,IT
1996-04-16,82.54,D,N,B,IT
```

In the VTL Studio Editor, you can type this simple transformation

`ds := ds_2;`

and check the results. You will notice that in the structure explorer, all components are correctly associated to roles and domains from the DSD

![immagine](https://github.com/user-attachments/assets/361afd3c-5b42-473a-8342-7242f6f47c48)

