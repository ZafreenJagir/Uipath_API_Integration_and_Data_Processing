# RPA-11-API-Integration-and-Data-Processing
###### NAME: ZAFREEN J
###### REGISTER NUMBER: 212223040252
## AIM:
To automate API integration and Data Processing in UiPath.

## ALGORITHM:
1.Get API Key from a weather provider (e.g., OpenWeatherMap).

2.Use Input Dialog to get the city name.

3.Create the API endpoint URL: Example: "https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_API_KEY&units=metric"

4.Use the HTTP Request activity:

Method: GET

URL: The full endpoint above

Set Output to a variable (e.g., responseWeather)

5.Use Deserialize JSON to parse responseWeather.

6.Extract values like:

Temperature: jsonObject("main")("temp").ToString

Description: jsonObject("weather")(0)("description").ToString

7.Display the result in a Message Box.

## DESIGN WORKFLOW:

<img width="1125" height="627" alt="image" src="https://github.com/user-attachments/assets/d4b92c74-9306-42f8-837d-4fd4d52c1d8e" />


<img width="1142" height="634" alt="image" src="https://github.com/user-attachments/assets/8a4ea483-6bd2-4a31-b9a1-cb0816c528b3" />


<img width="1145" height="632" alt="image" src="https://github.com/user-attachments/assets/5c6fd8b3-d1e3-45a6-8886-779277f4345f" />


<img width="998" height="631" alt="image" src="https://github.com/user-attachments/assets/68290e9f-82e3-4be3-9bad-90403dda5aa8" />


## OUTPUT:

<img width="612" height="331" alt="image" src="https://github.com/user-attachments/assets/5b21e24f-76ed-4efe-b916-d7bdc75d24a9" />


<img width="637" height="507" alt="image" src="https://github.com/user-attachments/assets/500eba31-4a3e-43bd-bd2e-81186fdf6ac8" />


## RESULT:
API integration and Data Processing in UiPath is automated successfully. 
