Once we worked out the details of how we wanted to approach this project (i.e. start with a smaller sensor matrix, progress to a larger one, then incorporate other functionalities and games), we began building the smaller prototype. 

The smaller prototype consisted of 13 columns and 7 rows. The conductive tape was difficult to get perfectly straight but we utilized the nonadhesive backing to try and keep the line as straight as possible and the rows and columns equally spaced. This adhesive tape was attached to printer paper, the velostat (our chosen resistive material) placed in between the two pieces of paper and taped together using duct tape. We had originally tried scotch tape but it did not hold everything, including each wire to the rows/columns, together well. At this point, we had decided for the future design that we would purchase double sided tape to hold the materials together. We also reasoned that if we got the same width as the rows/columns, we could use it as a spacer as well.

![mat](https://user-images.githubusercontent.com/47231937/57791340-997d1300-770a-11e9-83fc-9ab7d5e5ec8a.jpg)

With the first prototype, the sample code seemed easy enough to configure. We removed the code pertaining to the external ADC since the Arduino already has one built in. Another simple modification was changing the numbers of rows and columns. We found two versions of code that we were able to modify to get the python to work properly. One version utilized two libraries: FastMap and FastGPIO. The code that did not utilize the two libraries showed significant lag time between pressing the sensor matrix and the appearing on the computer. However, the one utilizing the libraries was thought to move faster. We did not find this to be true and continue to find a way to get the pressure timing more accurate. Our first attempt to correct this was done by changing the baud rate. We hoped that by increasing the rate at which the serial monitor is read/written to, it would more accurately depict the sensor matrix.

The best way to fix this delay seemed to be to integrate a clear buffer function in the python code for reading the serial monitor. There is still a slight delay but it is a few seconds now instead of over a minute. 

Once we moved on to the larger prototype, we faced many issues in the construction of the mat. The application of copper tape was more difficult to keep straight and properly space. The Velostat was also difficult to keep perfectly flat in between the two piece of paper with copper tape. We also had to be careful when soldering on the wires that we didn't cause the copper tape to lose its adhesive properties, due to the heat. It also became more important to keep the wires straight and correctly daisy chain the shift registers. 

![circuit](https://user-images.githubusercontent.com/47231937/57791926-deee1000-770b-11e9-934c-7ad75cac7c93.jpg)

Although our final mat still showed some of the same glitches as the first prototype, (i.e. slow display, a few rows being high always), it was much easier to see where pressure was being applied. Using this information, a program was created to direct a user where to stand to make it more "workout" related. The main issues came from animating the two plots using different data, through the matplotlib library. Eventually, this problem was resolved, however, appearance of this application could have been better. These are minor touches that could be worked out in a final production setting.

![plot](https://user-images.githubusercontent.com/47231937/57796987-6c832d00-7717-11e9-9c1f-75871af66aa7.png)

Work log and cost of prototype can be found in the image below. Overall, 28+ hours were recorded and $50 was spent on creating these two prototypes (not including individual hours and materials we already owned/were borrowing).

![work log and cost spreadsheet](https://github.com/kheiryrj/SmartMat/blob/master/worklogCost.png)