# What is VTL E&E

**VTL E&E** is an interpreter **engine and an editor** for the [Validation and Transformation Language](https://sdmx.org/?page_id=5096), a _declarative_, _metadata-driven_ language developed in the context of the [SDMX](https://sdmx.org) standard with the goal of standardizing data validations and transformations.

# Minimalistic and opinionated design

The E&E core libraries are developed in JAVA. The goal of this tool is to help users learn VTL and work with it in the most comfortable and usual way. For this reason, the preferred engine front-end is the RVTL R package (though the java engine can be used independently from R as well). The R package contains R functions to seamlessly communicate with the VTL engine and a _Shiny_ app called **VTLStudio** which offers a full Integrated Development Environment.

**Users can develop VTL code in the VTL Studio editor (with syntax highlighting and code suggestions):**

![immagine](https://github.com/user-attachments/assets/94c819f7-51b0-41d7-8e78-bc753d164996)

**They can easily browse the results (data and metadata):**

![immagine](https://github.com/user-attachments/assets/a908791e-3e3b-4e8e-8f51-e4d06dd329f6)

![immagine](https://github.com/user-attachments/assets/eef9750f-80d4-4fe7-89be-5662bd97df86)


**They can view the Directed Acyclic Graph that models the transformations they are developing:**

![immagine](https://github.com/user-attachments/assets/d35bda2e-2a63-4a73-9b9f-7c41e9d884d4)


**It is also possible to send R commands to the engine by means of the RVTL package functions:**

![immagine](https://github.com/user-attachments/assets/a9b57f73-08b9-47fb-9aaa-06f29d5d1616)


# Data and Metadata

With the VTL Engine it is possible to easily work with data stored in many different ways. The so called _environments_ provide a simple way to connect the engine with the most popular data source types (e.g. CSV files, local R data.frames, SDMX REST providers...). It is also possible to develop custom environments to connect the engine to your specific data storage.

_VTL E&E is an [open source](https://osiride-public/~896sia/VTL/$%7BscmUrl%7D) project led by Bank of Italy and built with [Apache Maven](http://maven.apache.org/)._  _The project is licensed under the [European Public License 1.2.](https://osiride-public/~896sia/VTL/$%7BlicenseUrl%7D)_
