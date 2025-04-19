## 1. Primary Data Source
- **Source:** IoT sensors — KY-015 (Temperature & Humidity), KY-018 (Light Intensity), and PMS7003 (Dust/PM2.5)
- **Collection Method:** Real-time data is collected using Node-RED and transmitted via MQTT (Mqttx).
- **Usage:** The data is used to analyze the relationship between weather conditions and traffic flow, aiding in congestion prediction.

## 2. Secondary Data Source
- **Source:** [TomTom Traffic API](https://developer.tomtom.com/traffic-api/documentation/traffic-flow/flow-segment-data)
- **Collection Method:** Traffic flow data is fetched every 5 minutes via scheduled API requests.
- **Usage:** Helps in examining how varying weather conditions influence real-time traffic patterns.

## 3. Developed APIs
### **API Endpoints**
- `/api/overview/pm25_speed/`
> **Description**: Returns the relationship between PM2.5 levels and current traffic speed.

> **Response Schema**: 
> ```
> class PMSpeedSchema(Schema):
>     pm2_5: float
>     current_speed: float
> ```

> **Example Response**:
> ```
> [
>     {
>         "pm2_5": 32.5,
>         "current_speed": 45.2
>     },
>     {
>         "pm2_5": 40.1,
>         "current_speed": 39.8
>     }
> ]
> ```
- `/api/overview/pm_time/`
> **Description**: Returns the relationship between PM2.5 levels and current traffic travel time.

> **Response Schema**: 
> ```
> class PMTimeSchema(Schema):
>     pm2_5: float
>     current_travel_time: float
> ```

> **Example Response**:
> ```[
>     {
>         "pm2_5": 32.5,
>         "current_travel_time": 45.2
>     },
>     {
>         "pm2_5": 40.1,
>         "current_travel_time": 39.8
>     }
> ]
> ```
- `/api/overview/light_speed/`
> **Description**: Returns the relationship between light levels and current traffic speed.

> **Response Schema**: 
> ```
> class LightSpeedSchema(Schema):
>     light: float
>     current_speed: float
> ```

> **Example Response**:
> ```[
>     {
>         "light": 660,
>         "current_speed": 45.2
>     },
>     {
>         "light": 820,
>         "current_speed": 39.8
>     }
> ]
> ```
- `/api/overview/correlation/`
> **Description**: Returns the relationship between PM2.5 levels and current traffic speed.

> **Response Schema**: 
> ```
> class CorrelationSchema(Schema):
>     light: float
>     temperature: float
>     humidity: float
>     pm2_5: float
>     current_speed: float
>     current_travel_time: float
> ```

> **Example Response**:
> ```[
>     {
>     "light": {
>       "light": 1,
>       "temperature": -0.014,
>       "humidity": -0.279,
>       "pm2_5": 0.156,
>       "current_speed": -0.28,
>       "current_travel_time": 0.091
>     },
>     "temperature": {
>       "light": -0.014,
>       "temperature": 1,
>       "humidity": -0.407,
>       "pm2_5": 0.095,
>       "current_speed": -0.048,
>       "current_travel_time": 0.062
>     },
> ]
> ```
- `/api/statistic/correlation`
- `/api/statistic/weather_data`
- `/api/statistic/descriptive`
- `/api/statistic/correlation`
- `/api/prediction/weather`


## 4. Data Visualization
- **Tools Used:** Chart.js
- **Visuals Provided:**
  - **scatter chart**  Displays the correlation between the top 3 weather conditions and traffic flow, focusing on values closest to ±1.
  - **histogram chart** Shows the distribution and frequency of collected weather data over time.


