### `POST /api/statistic/correlation`

**Description**  
Returns traffic flow predictions based on user-provided weather data.

**Response Input Schema**  
```python
class WeatherInputSchema(Schema):
    pm2_5: str
    light: str
    humidity: str
    temperature: str
```
**Example Response**
```
 {
    "current_speed": 44.78,
    "free_flow_speed": 64.51,
    "current_travel_time": 658.03,
    "free_flow_travel_time": 439.98
  }
```