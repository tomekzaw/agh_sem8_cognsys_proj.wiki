## MVP
* list multiple beacons
* implement example mocks on ESP
  * public transport vehicles
    ```json
    {"type":"BUS","route":"139","direction":"Miasteczko Studenckie AGH"}
    ```
  * traffic lights
    ```json
    {"type":"TRAFFIC_LIGHTS","current":"RED","next":"GREEN","seconds":12}
    ```
* proper voice messages

## Nice to have
* send signal to device (e.g. disable closing vehicle doors automatically)
* check if app has Bluetooth permissions
* check is Bluetooth & Location enabled
* estimate distance
* asymmetric cryptography