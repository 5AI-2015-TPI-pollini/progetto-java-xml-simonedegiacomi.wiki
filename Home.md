#WeatherProject - Wiki

***
## Configuration File
WeatherProject use a configuration file called '.wpconfig' where are stored the proxy configuration and the api key used to query the OpenWeatherMap service.

***
## Retriving Data
### Geocode: Address to Coordinate
When the user start typing, the program start a new thread and make an http connection to google, specifing the inserted address. When the result is retriver in XML or JSON the response is analized:
* XML: The data is retrived from the XML Document using XPath. In this case the data extracted from the docuement are the coordinate and the fformatted string of the address (the complete name).
* JSON: Using JSON the response is parsed using the JSONObject Library.

Because the response can contains more than one address, the program shows a list of matching addresses.
### OpenWeatherMap: Weather data from coordinate
When the user click on an address the meteo data is retrived. In this case 2 http connections are made:

1. The request for the current weather data
2. The request fot the weather forecast data (for the next 5 days)

Also in 
