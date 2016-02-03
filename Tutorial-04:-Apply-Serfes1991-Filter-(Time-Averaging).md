# Tutorial 04: Apply Serfes1991 Filter (Time-Averaging)

##### Step 1
Load the test data as described in the [first tutorial][tutorial01]. Additionally add node **Serfes Filter** and connect it with "readXLS.0".

<a href="https://cloud.githubusercontent.com/assets/14345411/12781256/87ccd2b8-ca73-11e5-9b9b-e660e50848c5.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12781256/87ccd2b8-ca73-11e5-9b9b-e660e50848c5.png" width="30%" ></a>

##### Step 2
Now select node "Serfes Filter.0" and take a look at *Node Controls*. Select a column with date-time information in *datetime*. Then hit the button *Calculate N* to get the number of measurements per day in current data-set automatically or manually type an integer (not recommended). An integer 144 appears in the field *N* of *Node Controls* (the test data-set contains measurements every 10 minutes, making it 24\*60/10 = 144 measurements per day). This *N* is a key parameter for further processing (see [method description][serfes91] for details). Finally click *Apply Filter* button.

<a href="https://cloud.githubusercontent.com/assets/14345411/12781257/87e57070-ca73-11e5-83b1-e8b01518951c.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12781257/87e57070-ca73-11e5-83b1-e8b01518951c.png" width="30%" ></a>

##### Step 3
Node "Serfes Filter.0" have done the calculation and have placed the result in the terminal "Out". To view the result add new node of type **QuickView** and connect it to "Serfes Filter.0"'s output terminal. Now in the *Node Controls* of "QuickView.0" we can see, that 4 new data-columns were added:
- Well_1_timeAverage 
- Well_2_timeAverage
- Well_3_timeAverage 
- River_timeAverage

<a href="https://cloud.githubusercontent.com/assets/14345411/12781259/87f29502-ca73-11e5-8fc8-15cb535bf684.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12781259/87f29502-ca73-11e5-8fc8-15cb535bf684.png" width="30%" ></a>

##### Step 4
Let's now inspect filtered results. To do that, we will plot time-series on one canvas (see this [tutorial][tutorial02] for details). On the screenshot below only two time-series "River" and "River\_timeAverage" are compared, but of course you may add also well-time-series as well. In this example? river water-level was plotted with orange, where filtered time-series is colored with green.  

<a href="https://cloud.githubusercontent.com/assets/14345411/12781258/87f2b9a6-ca73-11e5-8ce6-468958657704.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12781258/87f2b9a6-ca73-11e5-8ce6-468958657704.png" width="30%" ></a>
<a href="https://cloud.githubusercontent.com/assets/14345411/12781261/8b44e7fa-ca73-11e5-97a4-1cb43b320d9a.png"><img src="https://cloud.githubusercontent.com/assets/14345411/12781261/8b44e7fa-ca73-11e5-97a4-1cb43b320d9a.png" width="30%" ></a>


[tutorial01]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-01:-Read-Excel-File>
[tutorial02]: <https://github.com/cdd1969/pygwa/wiki/Tutorial-02:-Plot-Timeseries>
[serfes91]: <my_link>