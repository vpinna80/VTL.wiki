### Open VTL Studio
From an R session, load the RVTL package:

`library(RVTL)`

and launch the shiny app:

`vtlStudio()`

This will open the VTLStudio app in your default browser. 

### Write your first transformation

By default, a new session, named _test_, will be created and displayed in the _Active VTL Session_ choice list in the left. The editor is ready for your code. As an example, you can type the following transformation that only involves scalar values:

`a:=1.23;` <br>
`b:=a*12;` <br>
`c:=a+b;` <br>
`d:=c*b;` <br>
`e:=a;` <br>

![immagine](https://github.com/user-attachments/assets/5e6fae80-7f39-4dc3-b4d1-db948c651126)

To compile the code, press the **compile** button (or Ctrl+Enter). 

### Check the results

Now you can check the results in the _Dataset Explorer_ 

![immagine](https://github.com/user-attachments/assets/04b8f2fd-1e77-4c8c-81a6-cdf107a834ca)

and you can also look at the structure of the results in the _Structure Explorer_

![immagine](https://github.com/user-attachments/assets/6f239291-60f4-49d3-bfe5-c625373f3db5)

Finally, you can view the DAG of this transformation in the _Graph Explorer_

![immagine](https://github.com/user-attachments/assets/741d2ce7-4dde-424a-86e5-848d464759b6)

Now you can try to write your own scalar transformation. Please remember that, to have the VTL engine process your code, you always have to **compile** it. 


***


> Working with scalars is quick and easy, but not very useful. Real world data comes in the form of datasets: if you want to learn how to load your data into the engine and to work with it, you can check the _Data Environments_ and _Metadata Repositories_ sections of this wiki.
