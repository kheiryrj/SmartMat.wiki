**Video Demo:**
[Pressure Sensor Matrix Mat](https://youtu.be/BkWmWEwjrbw)

**Construction:**

The mat itself is made from velostat and copper tape. To construct the final large prototype, we used white paper to put the copper tape and double-sided tape strips. We placed each 5mm copper strip on the white paper and separated the strips with 5mm double sided tape. The bottom of the mat had 48 columns of copper tape and the top of the mat had 44 rows of copper tape. Separating the two different layers of copper tape was the sheet of velostat. [Velostat is a piezoresistive material, which means that its resistance decreases when pressure is applied to it](https://www.kobakant.at/DIY/?p=381). Using velostat to make our pressure mat allowed us to use one large sheet instead of many small pressure sensors, making it a much more economical approach. The copper tape connected horizontally on one side of the velostat and vertically on the other created a pressure matrix with squares where the copper tape could conduct through the velostat when pressure was applied. To make sure we had the best connections, we soldered each wire to the copper tape strips before connecting them to the breadboard.
 
![](https://user-images.githubusercontent.com/47231937/57791340-997d1300-770a-11e9-83fc-9ab7d5e5ec8a.jpg)
The two layers of copper tape on white paper before the Velostat and wires are attached

![](https://user-images.githubusercontent.com/47231937/57791355-a00b8a80-770a-11e9-87cf-abe822557256.jpg)
Construction of the copper tape columns and rows spaced with strips of double sided tape

![](https://user-images.githubusercontent.com/47231937/57791363-a568d500-770a-11e9-8769-4b7780101bc3.jpg)
One layer of copper tape with the Velostat and wires attached

**Circuit:**

Our circuit was composed of (6) 74LS151 multiplexers, (6) 74HC595N shift registers, (44) 220 ohm resistors, and an Arduino UNO. The rows of copper tape were connected to the multiplexers' inputs, and the columns were connected to the shift registers' outputs. We daisy chained all six of the shift registers together so we could minimize the number of Arduino digital pins needed. The shift registers were used to apply a positive/high voltage to each column of copper strips one by one, while the voltage of each row was read from the multiplexers. Matching of the applied and read high voltages indicates where pressure is applied, as a high voltage can only be read on the rows when enough pressure is applied on the velostat to reduce its resistance. Therefore, pressure on an area with copper tape on either side will correspond to a high reading on a single row, which, when combined with the column that currently has voltage applied, will reference a single square on the data visualization. 

![](https://user-images.githubusercontent.com/47231937/57791926-deee1000-770b-11e9-934c-7ad75cac7c93.jpg)
Completed circuit for large size prototype

![](https://user-images.githubusercontent.com/47231937/57791941-e9100e80-770b-11e9-933b-f0a15cf0b600.jpg)
Six multiplexers attached to the rows of copper tape

![](https://user-images.githubusercontent.com/47231937/57791948-ee6d5900-770b-11e9-9df5-12640eafa1e4.jpg)
Six shift registers attached to the columns of copper tape

![](https://user-images.githubusercontent.com/47231937/57791974-f7f6c100-770b-11e9-9015-e9805a3a07f6.jpg)
Arduino Pins

**Code:**

We used code from an example pressure sensor matrix project made by Marco Reps. This original code is uploaded to our [GitHub](https://github.com/kheiryrj/SmartMat/blob/master/sensor_matrix_arduino.ino). The code had libraries that were supposed to make the mapping of the sensor matrix faster, however we could not get these functions to work with our prototype. Our final code ended up being a modified version without the faster functions. 

We also were able to remove the portion of the code that referred to an analog to digital converter. The microcontroller we used, Arduino UNO, already has the capability to convert analog to digital so we did not need an external ADC like the example project did. 

In the code we kept the FastGPIO library, which is used in the “loop” method. This method cycles through the rows and columns of the matrix. The reading from the multiplexers is then read by the serial monitor and used for the Python code to create the heat map.

The Python code was used for creating the heat maps of pressure readings. The original code can be found [here](https://github.com/kheiryrj/SmartMat/blob/master/pc-software.py) and is from the same project as our example Arduino code. We modified the original code to include another plot using the Python matplot library. This plot was a heat map of different foot placements. The intended purpose is to guide users through specified moves by showing where their feet should be on the mat. For our prototype we included 3 different moves.

The Python program compares where the pressure the user is placing on the mat is and the range constraints of the specified move. Once these match up, the program will move on to the next move.

![](https://user-images.githubusercontent.com/47231937/57796987-6c832d00-7717-11e9-9c1f-75871af66aa7.png) 

Right: Current mapping of pressure on map
Left: Where user should move to