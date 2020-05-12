## Sources of Data
The two major aquifers in the Green River Lowlands are the Tampico and Sankoty aquifers.  We used two sources of data to determine the properties of these aquifers.  First, a 36-hour aquifer test for the Tampico was conducted in Sterling, IL in 1962.  Second, a 3-hour aquifer test for the Sankoty was conducted in Princeton, IL in 1980.

## Method
The initial approach to determining the properties of these aquifers was to follow the method used when the aquifer tests were conducted, in order to provide a baseline.  In Python, the data points from the tests were plotted on an x-axis with a logarithmic scale.  Then, the Theis equation was fitted to a subset of the data that.  The initial subset of data used was the same used when the aquifer tests were conducted.  These plots, with the Theis equation fitted to a subset of the data, can be found below.

![](https://github.com/iordach1/GEOL572-GRL/blob/master/aqtests/Tampico_AqTest.png?raw=true)
![](https://github.com/iordach1/GEOL572-GRL/blob/master/aqtests/Sankoty_AqTest.png?raw=true)

## Results
As might be expected, the results calculated by our code very closely match those determined in the initial aquifer tests.  Since the same data points were used, this just means that the code functions as intended to fit the Theis equation to a chosen subset of data.

The Tampico aquifer was found to have the following properties:
* Storage coefficient (S) = 0.35
* Transmissivity (T) = 24,504 ft^2/d

The Sankoty aquifer was found to have the following properties:
* Storage coefficient (S) = 8.3E-7
* Transmissivity (T) = 40,694 ft^2/d

The thickness of the Tampico ranged from roughly 25 ft to 65ft in the ILWATERS well-log data. The thickness of the Sankoty ranged from roughly 20 ft to 160 ft. Using rough estimates of hydraulic conductivity where T = K*H, hydraulic conductivity of the Tampico (###) and of the Sankoty (###) 

Using the GRL-Model allowed for transmissivity maps to be made. These transmissivity maps were calculated by using the associated work where we have our analytically derived 

![](https://github.com/iordach1/GEOL572-GRL/blob/master/images/transmissivitynormal.PNG)
![](https://github.com/iordach1/GEOL572-GRL/blob/master/images/transmissivitylogarithmic.PNG)
