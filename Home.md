#WeatherProject - Wiki

***
## Used Technologies:
* **JavaFX**: used to create the GUI
* **Google Geocode**: used to find the coordinates of an address
* **OpenWeatherMap**: used to retrive weather informations
* **HTTP**: used to request and retrive the data
* **XML** and **JSON**: type of response data
* **XPath**: used to easily extract informations from a XML document
* **JSON Object Library**: used to parse and extract data from the JSON response
* **Java Properties**: used to store the app onfiguration

***
## How does it work?
### Retriving Data
All the data is retrived from http connections, that are made in separate thread. Once the data is retrived and all the informations are extracted, a new Runnable containing the code needed to update the graphics is created and the gui is informed to execute that function on the graphics thread.
#### Geocode: Address to Coordinate
When the user start typing, the program start a new thread and make an http connection to google, specifing the inserted address. When the result is retriver in XML or JSON the response is analized:
* XML: The data is retrived from the XML Document using XPath. In this case the data extracted from the docuement are the coordinate and the fformatted string of the address (the complete name).
* JSON: Using JSON the response is parsed using the JSONObject Library.

Because the response can contains more than one address, the program shows a list of matching addresses.
#### OpenWeatherMap: Weather data from coordinate
When the user click on an address the meteo data is retrived. In this case 2 http connections are made:

1. The request for the current weather data
2. The request for the weather forecast data

The response can be a XML document oer a JSON object:
* XML: The data is extracted with XPath like the GeoCode response.
* JSON: The JSON is parsed with the same library as GeoCode.

From the first resposnse the involved data are the description, temperatures, pressure, humidity and the name of the icon, while from the forecast response the involved data are temperature, description, time and icon

#### Weather Icons
Finally are downloaded the icons, always from OpenWeatherMap. The icons are in png format, and once they are retriver, a new Image (javafx.image) is instanciated.

### Keep the configuration
WeatherProject use a configuration file called 'wp_config.xml' where are stored the proxy configuration and the api key used to query the OpenWeatherMap service. This file can be edited from the 'Preferences' window inside the program or manually editing the XML file. Inside the code, a singleton class called Config loads this file at the beginning. When the user change something from the preferences window, the program saves the file and applies the new configuration, setting the proxy or instantiating new objecs. When the proxy informations are changed, the program also make a new test connection to verify the new settings.

***
### UML Diagram
#### Classes
You can find the classes uml diagram at: https://github.com/5AI-2015-TPI-pollini/progetto-java-xml-simonedegiacomi/blob/master/uml/classes.svg