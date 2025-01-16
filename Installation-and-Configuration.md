# Installation of the RVTL package

Requirements:

* Java >= 11
* R >= 4.3.2
* R packages: <br>`install.packages(c('rJava', 'R6', 'shiny', 'igraph', 'networkD3', 'shinydashboard', 'shinyjs', 'sortable', 'DT', 'data.table'))`

To install:

Download the package from the _releases_ section of the repository and install it as a standard R package: 

`install.packages("full path to package", repos = NULL, type = "source")`

> Unfortunately, due to the size of the libraries and the CRAN limitations to this regards, it was not possible to store the package in CRAN.

> Note that rJava has to be linked to the local Java (>= 11) installation. If your default java version does not comply, you can force the link using the JAVA_HOME env variable. E.g. in R: **Sys.setenv(JAVA_HOME="C:\\path\\to\\JAVA\\jdk-11.x.x.x")**

Once installed, you can load the package as usual in R:

`library(RVTL)`

and then you can launch **vtlStudio**

`vtlStudio()`

![immagine](https://github.com/user-attachments/assets/415e25f8-f3fd-4eb6-bd5a-47cc0b6792a1)

# Configuration

## Proxy settings
In case you are behind a proxy and you need to connect to the internet (e.g. to use the SDMX environment), you can configure your proxy settings in the *Network Settings* panel of VTL Studio.

![immagine](https://github.com/user-attachments/assets/5f90bdd4-0acb-4063-9c60-62d050be249b)

## Data and Metadata sources settings

You can decide which type of data and metadata source to enable in the *Engine Settings* panel of VTL Studio. The characteristics of the available _Data Environments_ and _Metadata Repositories_ will be detailed later in the specific sections of this wiki.

![immagine](https://github.com/user-attachments/assets/bfd8ea3e-ce39-484d-ad08-c627c5f8cb71)
