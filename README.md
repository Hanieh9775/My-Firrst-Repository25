<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Weather App</title>
    <style>
        body {
            margin: 0;
            background: #111;
            color: #fff;
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }
        .card {
            width: 350px;
            background: #1e1e1e;
            border-radius: 15px;
            text-align: center;
            padding: 25px;
            box-shadow: 0 0 20px #00ffe7;
        }
        input {
            width: 80%;
            padding: 12px;
            border-radius: 8px;
            border: none;
            margin-bottom: 10px;
            outline: none;
            font-size: 16px;
        }
        button {
            width: 85%;
            padding: 12px;
            background: #00ffe7;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            margin-bottom: 15px;
            font-size: 16px;
            font-weight: bold;
            transition: .3s;
        }
        button:hover {
            background: #00b5a4;
        }
        .weather {
            display: none;
        }
        .icon {
            width: 80px;
        }
        h2 {
            margin: 10px 0;
        }
    </style>
</head>
<body>

    <div class="card">
        <h2>Weather App</h2>
        <input id="cityInput" type="text" placeholder="Enter city...">
        <button onclick="getWeather()">Get Weather</button>

        <div class="weather" id="weatherBox">
            <img id="icon" class="icon">
            <h2 id="cityName"></h2>
            <p id="temp"></p>
            <p id="desc"></p>
        </div>
    </div>

<script>
    async function getWeather() {
        const city = document.getElementById("cityInput").value;
        if (!city) {
            alert("Please enter a city name!");
            return;
        }

        const apiKey = "https://api.open-meteo.com/v1/forecast?latitude=35&longitude=51&current_weather=true";

        try {
            const res = await fetch(apiKey);
            const data = await res.json();
            
            document.getElementById("cityName").innerText = city;
            document.getElementById("temp").innerText = 
                "Temperature: " + data.current_weather.temperature + "°C";
            document.getElementById("desc").innerText = 
                "Windspeed: " + data.current_weather.windspeed + " km/h";
            document.getElementById("icon").src = "https://cdn-icons-png.flaticon.com/512/869/869869.png";

            document.getElementById("weatherBox").style.display = "block";
        } catch (error) {
            alert("Error fetching weather!");
        }
    }
</script>

</body>
</html>
