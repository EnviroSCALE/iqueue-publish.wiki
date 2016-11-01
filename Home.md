# Before Starting
Python version 2.7.3
## Dependencies
* bitstruct  
* plotly
* paho-mqtt
      
To install a python package via pip:
> > > > > > > pip install paho-mqtt

### Setting up plotly   
https://plot.ly/python/getting-started/  
** Issues **:   
- use py.plot instead of py.iplot in case you run into KeyError: 'plotly_domain' (Ref: http://stackoverflow.com/questions/34929778/keyerror-plotly-domain-when-using-plotly-to-do-scatter-plot-in-python)


## Steps to collect:
**Step 1.** Run publish_script.py.   
   
* This will collect "ENCODED BITSTRUCT PACKED" data sent from pi, DECODE it and STORE in "data.sqlite" db file. If data.sqlite does not exist already create one by calling "init_db" function in "sqlite_db.py".   
* It also sends data in json format to MQTT broker. (also to SCALE dashboard)
   
You MUST complete step 1 first for the following to work.   
**Step 2.** To publish to freeboard, run dweet_publish.py. (To check that it works, go to: https://dweet.io/follow/iotEnviroSCALE_BUET, https://freeboard.io/board/AnH7Wi)   
**Step 3.** To publish to plotly, run plotly/humidity, plotly/temperature ... (To check, visit: https://plot.ly/~enviro_scale/)   
**Step 4.** [optional] to test what is being sent, you can run final_subscriber.py   