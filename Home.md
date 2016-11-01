# Before Starting
Python version 2.7.3
## Dependencies
* bitstruct
* json
* paho-mqtt
* sqlite3   
To install a python package via pip:
> > > > > > > pip install paho-mqtt


## Steps to collect:
1. Run publish_script.py.   

* This will collect "ENCODED BITSTRUCT PACKED" data sent from pi, DECODE it and STORE in "data.sqlite" db file. If data.sqlite does not exist already create one by calling "init_db" function in "sqlite_db.py".   
* It also sends data in json format to MQTT broker. (also to SCALE dashboard)

2. To publish to freeboard, run dweet_publish.py
3. To publish to plotly, run plotly/humidity, plotly/temperature .....
4. [optional] to test what is being sent, you can run final_subscriber.py