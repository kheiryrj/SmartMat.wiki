**Construction:**

The mat itself is made from velostat and copper tape. To construct the final large prototype, we used white paper to put the copper tape and double-sided tape strips. We placed each 5mm copper strip on the white paper and separated the strips with 5mm double sided tape. The bottom of the mat had 48 columns of copper tape and the top of the mat had 44 rows of copper tape. Separating the two different layers of copper tape was the sheet of velostat. Velostat is a piezoresistive material which means that its resistance decreases when pressure is put on it (https://www.kobakant.at/DIY/?p=381). Using velostat to make our pressure mat allowed us to use one large sheet instead of many small pressure sensors making it a much more economical approach. The copper tape created a pressure matrix with the velostat. To make sure we had the best connections we soldered each wire to the copper tape strips before connecting them to the breadboard.
 
Insert pictures of mat

**Circuit:**

Our circuit was composed of (6) 74LS151 multiplexers, (6 )74HC595N shift registers, (44) 220 ohm resistors, and an Arduino UNO. The rows of copper tape went into the multiplexers and the columns went into the shift registers. We daisy chained all six of the shift registers together so we could minimize the number of Arduino digital pins needed. A positive/high voltage is applied to each column of copper strips one by one, while also going through each row of copper strips and reading its voltage.

Insert picture of circuit diagram

**Code:**