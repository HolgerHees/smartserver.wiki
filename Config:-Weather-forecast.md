## Setup you the weather forecast service

The weather forecast service is using the rest api from [api.weather.mg](https://api.weather.mg/). 

### How to enable or disable

To use this service, you need a custom login. 

Private usage is for free, so [contact them](https://www.meteogroup.com/support) to obtain your login data.

After you got it, set your username and password in the variables `vault_weather_api_username` and `vault_weather_api_password` in the file `config/myserver/vault/vault.yml`

If the service is configured, you get a weather forecast overview in the webui and it makes the forecast data available for openhab.

![Forecast](img/weather_forecast.jpg "Forecast overview")

To disable this service, just set the variable `vault_weather_api_username` to an empty string.

### Example usage

Additional use cases are, an optimized [heating control](http://www.intranet-of-things.com/smarthome/house/heating/control/) which takes care about forecast data or a embedded visualization in a [wall mounted tablet](http://www.intranet-of-things.com/smarthome/infrastructure/control/display/).
