## Sources of Data
The two major aquifers in the Green River Lowlands are the Tampico and Sankoty aquifers.  We used two sources of data to determine the properties of these aquifers.  First, a 36-hour aquifer test for the Tampico was conducted in Sterling, IL in 1962.  Second, a 3-hour aquifer test for the Sankoty was conducted in Princeton, IL in 1980.

## Method
The initial approach to determining the properties of these aquifers was to follow the method used when the aquifer tests were conducted, in order to provide a baseline.  In Python, the data points from the tests were plotted on an x-axis with a logarithmic scale.  Then, the Theis equation was fitted to a subset of the data that.  The initial subset of data used was the same used when the aquifer tests were conducted.  These plots, with the Theis equation fitted to a subset of the data, can be found below.

![](https://drive.google.com/file/d/1HLExv0GyP1gOUjsdrIiZH4ZycKr5LLCQ/view?usp=sharing)
![](https://drive.google.com/file/d/1mq7erRyJX9R8nlzlJ8g5XsBTSFKiORCm/view?usp=sharing)

![](https://drive.google.com/open?id=1mq7erRyJX9R8nlzlJ8g5XsBTSFKiORCm)
![](https://drive.google.com/open?id=1HLExv0GyP1gOUjsdrIiZH4ZycKr5LLCQ)

## Results
As might be expected, the results calculated by our code very closely match those determined in the initial aquifer tests.  Since the same data points were used, this just means that the code functions as intended to fit the Theis equation to a chosen subset of data.

The Sankoty aquifer was found to have the following properties:
* Storage coefficient (S) = 8.3E-7
* Transmissivity (T) = 40,694 ft^2/d

The Tampico aquifer was found to have the following properties:
* Storage coefficient (S) = 0.35
* Transmissivity (T) = 24,504 ft^2/d

## Discussion