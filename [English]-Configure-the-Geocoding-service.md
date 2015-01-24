The GEOSPATIAL_NAME service is used to geolocalize users when they register on Airesis, it is based on the service: [http://www.geonames.org/](http://www.geonames.org/). The 'username' parameter is required for each request that Airesis run on Geonames server.

1. Register for the service through the following address: [http://www.geonames.org/login](http://www.geonames.org/login)

2. You will then receive an email with a confirmation link and after you have confirmed the email you can enable your account for the webservice here: [http://www.geonames.org/manageaccount](http://www.geonames.org/manageaccount)

3. At this point, you must enter the username of your Geonames account in the parameter GEOSPATIAL_NAME of application.yml file of Airesis in this way: 

> GEOSPATIAL_NAME: "enter here your username"