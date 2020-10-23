# services.dart
* sensorData @ `http://okyang.pythonanywhere.com/recentsensordata`
* controlGrowth @ `http://okyang.pythonanywhere.com/usercontrolgrowth`
* userDemo @ `http://okyang.pythonanywhere.com/userdemo`
* getSensorData() calls http.get sensorData and returns sensorPostFromJson
* sensorPostFromJson() takes a str and returns a SensorPostGet object
* SensorPostGet is a class with the function SensorPostGet() that takes a json object and returns a SensorReading object of all the control growth factors
