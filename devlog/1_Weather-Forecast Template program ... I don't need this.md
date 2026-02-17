# Weather Forecast Template App ... ?

When first time installing / setup for ASP .NET Core webAPI, it's giving us template files and project.

```bash
dotnet new webapi -controllers -f net10.0
```

But one of those file is ... weather forecast.

![Weather Forecast](img/weather-forecast.png)

```c#
namespace _2026_Allocella_backend;

public class WeatherForecast
{
    public DateOnly Date { get; set; }

    public int TemperatureC { get; set; }

    public int TemperatureF => 32 + (int)(TemperatureC / 0.5556);

    public string? Summary { get; set; }
}
```

**But why?**
I don't need this.
Please.
And thank you.

## P.S
It's for testing build result as initial JSON file.
![W](img/weather-forecast-1.png)