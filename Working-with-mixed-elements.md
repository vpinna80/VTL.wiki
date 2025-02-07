# Mixing elements from JSON, SDMX, CSV and R

The JSON and SDMX repositories can be used together to leverage the power of SDMX metadata associating it with local data. In the following examples we'll show how to configure the engine to work with CSV and R data. 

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

![immagine](https://github.com/user-attachments/assets/9a6d657a-4afd-46d0-8fba-bef6f6bb87c6)

This is the content of the metadata json file (note the **CL_FREQ** type for the **id_2** identifier)

**ex_sdmx_cl.json**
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

![immagine](https://github.com/user-attachments/assets/8e29eaf7-c863-45a2-8d99-976a91dadb33)

This time the JSON metadata contents are quite simple

**ex_sdmx_dsd.json**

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

**ds_2.csv**

```
TIME_PERIOD,OBS_VALUE,OBS_STATUS,OBS_CONF,FREQ,EER_TYPE,EER_BASKET,REF_AREA,COLLECTION,TITLE_TS,OBS_PRE_BREAK,TIME_FORMAT,UNIT_MEASURE
1996-04-11,82.62,A,F,D,N,B,IT,A,Italy - Nominal - Broad (64 economies),_N,,000
1996-04-12,82.63,A,F,D,N,B,IT,A,Italy - Nominal - Broad (64 economies),_N,,000
1996-04-13,1.0,H,F,D,N,B,IT,A,Italy - Nominal - Broad (64 economies),_N,,000
1996-04-14,1.0,H,F,D,N,B,IT,A,Italy - Nominal - Broad (64 economies),_N,,000
1996-04-15,82.76,A,F,D,N,B,IT,A,Italy - Nominal - Broad (64 economies),_N,,000

```

In the VTL Studio Editor, you can type this simple transformation

`ds := ds_2;`

and check the results. You will notice that in the structure explorer, all components are correctly associated with roles and domains from the DSD

![immagine](https://github.com/user-attachments/assets/361afd3c-5b42-473a-8342-7242f6f47c48)

