<?php
header("Content-Type: application/json");

class WeatherFetcher {
    private $apiUrl = "https://api.open-meteo.com/v1/forecast";

    public function getWeather($latitude, $longitude) {
        $url = $this->apiUrl . "?latitude={$latitude}&longitude={$longitude}&current_weather=true";

        $response = file_get_contents($url);
        if ($response === FALSE) {
            return ["error" => "Unable to fetch weather data"];
        }

        $data = json_decode($response, true);
        return [
            "location" => [
                "latitude" => $latitude,
                "longitude" => $longitude
            ],
            "weather" => $data["current_weather"] ?? "No data available",
            "timestamp" => date("Y-m-d H:i:s")
        ];
    }
}

$weather = new WeatherFetcher();
echo json_encode($weather->getWeather(56.6636, 22.4911), JSON_PRETTY_PRINT); // Example: Saldus, Latvia
