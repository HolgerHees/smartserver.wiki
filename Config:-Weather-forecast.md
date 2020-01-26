### Setup you the weather forecast service

The weather forecast service is using the rest api from [api.weather.mg](https://api.weather.mg/). 

To use this service, you need a custom login. 

Private usage is for free, so [contact them](https://www.meteogroup.com/support) to obtain your login data.

After you got it, set your username and password in the variables `vault_weather_api_username` and `vault_weather_api_password` in the file `config/myserver/vault/vault.yml`

To disable this service, just set the variable `vault_weather_api_username` to an empty string.

If the service is configured and enabled, you get a weather forecast overview in the webui and it makes the forecast data available for openhab.

![Forecast](img/weather_forecast.jpg "Forecast overview")


 
