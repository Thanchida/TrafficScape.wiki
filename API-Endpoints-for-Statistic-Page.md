### 📌 `GET /api/statistic/correlation`

**Description**  
Returns the correlation matrix between weather parameters.

**Response Schema**  
_Nested correlation values for each weather feature._

```python
class WeatherSchema(Schema):
    light: float
    temperature: float
    humidity: float
    pm2_5: float
```
**Example Response**
```
[
  {
    "light": {
       "light": 1,
       "temperature": -0.01,
       "humidity": -0.283,
       "pm2_5": 0.158
     },
     "temperature": {
       "light": -0.01,
       "temperature": 1,
       "humidity": -0.402,
       "pm2_5": 0.112
     },
]
```
### 📌 `GET /api/statistic/correlation`
**Description**: Returns the correlation matrix of weather.

**Response Schema**: 
```python
class WeatherSchema(Schema):
     light: float
     temperature: float
     humidity: float
     pm2_5: float
```
**Example Response**:
```
 [
     {
     "light": {
       "light": 1,
       "temperature": -0.01,
       "humidity": -0.283,
       "pm2_5": 0.158
     },
     "temperature": {
       "light": -0.01,
       "temperature": 1,
       "humidity": -0.402,
       "pm2_5": 0.112
     },
 ]
 ```

### 📌 `GET /api/statistic/weather_data`
**Description**: Returns the weather data.

**Response Schema**: 
 
```python
class WeatherSchema(Schema):
     light: float
     temperature: float
     humidity: float
     pm2_5: float
```

**Example Response**:
```
[
     {
       "light": 2050.44,
       "temperature": 33,
       "humidity": 59,
       "pm2_5": 52
     },
 ]
```

### 📌 `GET /api/statistic/descriptive`
**Description**: Returns descriptive of the weather data.

**Response Schema**: 
 
```python
 class StatBlock(Schema):
     avg: float
     stddev: float
     min: float
     max: float

 class DescriptiveStatSchema(Schema):
     light: StatBlock
     temperature: StatBlock
     humidity: StatBlock
     pm2_5: StatBlock
```

**Example Response**:
```
[
    {
     "light": {
       "avg": 339.86,
       "stddev": 469.41,
       "min": 82.34,
       "max": 2050.44
     },
 ]
```