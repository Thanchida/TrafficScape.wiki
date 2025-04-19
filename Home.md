## 1. Primary Data Source
- **Source:** IoT sensors — KY-015 (Temperature & Humidity), KY-018 (Light Intensity), and PMS7003 (Dust/PM2.5)
- **Collection Method:** Real-time data is collected using Node-RED and transmitted via MQTT (Mqttx).
- **Usage:** The data is used to analyze the relationship between weather conditions and traffic flow, aiding in congestion prediction.

## 2. Secondary Data Source
- **Source:** [TomTom Traffic API](https://developer.tomtom.com/traffic-api/documentation/traffic-flow/flow-segment-data)
- **Collection Method:** Traffic flow data is fetched every 5 minutes via scheduled API requests.
- **Usage:** Helps in examining how varying weather conditions influence real-time traffic patterns.

## 3. Developed APIs
- `/api/statistic/correlation`
> **Description**: Returns the correlation matrix of weather.

> **Response Schema**: 
> ```
> class CorrelationSchema(Schema):
>     light: float
>     temperature: float
>     humidity: float
>     pm2_5: float
> ```


- `/api/statistic/weather_data`
> **Description**: Returns the weather data.

> **Response Schema**: 
> ```
> **Example Response**:
> ```
> [
>     {
>     "light": {
>       "light": 1,
>       "temperature": -0.01,
>       "humidity": -0.283,
>       "pm2_5": 0.158
>     },
>     "temperature": {
>       "light": -0.01,
>       "temperature": 1,
>       "humidity": -0.402,
>       "pm2_5": 0.112
>     },
> ]
> ```
> class WeatherSchema(Schema):
>     light: float
>     temperature: float
>     humidity: float
>     pm2_5: float
> ```

> **Example Response**:
> ```
> [
>     {
>       "light": 2050.44,
>       "temperature": 33,
>       "humidity": 59,
>       "pm2_5": 52
>     },
> ]
> ```
- `/api/statistic/descriptive`

- `/api/statistic/correlation`
- `/api/prediction/weather`


## 4. Data Visualization
- **Tools Used:** Chart.js
- **Visuals Provided:**
  - **scatter chart**  Displays the correlation between the top 3 weather conditions and traffic flow, focusing on values closest to ±1.
  - **histogram chart** Shows the distribution and frequency of collected weather data over time.


