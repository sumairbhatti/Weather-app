# Weather-app
Create a python code that give us live weather details 
Weather App*: Build a weather app that fetches data from a public API (e.g., OpenWeatherMap) and displays the current weather for a given location.
import requests
import json

def get_weather(api_key, city):
    base_url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric"
    response = requests.get(base_url)
    return response.json()

def display_weather(weather_data):
    print(f"Weather in {weather_data['name']}:")
    print(f"Description: {weather_data['weather'][0]['description']}")
    print(f"Temperature: {weather_data['main']['temp']}°C")
    print(f"Humidity: {weather_data['main']['humidity']}%")
    print(f"Wind Speed: {weather_data['wind']['speed']} m/s")

def main():
    api_key = input("Enter your OpenWeatherMap API key: ")
    city = input("Enter the city name: ")
    weather_data = get_weather(api_key, city)
    if weather_data["cod"] == "404":
        print("City not found!")
    else:
        display_weather(weather_data)

if __name__ == "__main__":
    main()
