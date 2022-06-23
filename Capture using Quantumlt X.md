1. Goto Quantumult X settings page, turn on HTTP Debug function, make sure Quantumult X runs in background.

<p align="center">
  <img width="460" src="images/Quantumult%20X/3.jpg">
</p>

2. Launch Petkit App, click your petkit feeder device and then click settings icon on the top right corner. 
3. Exit Petkit App, goto Quantumult X settings page, turn off HTTP Debug function.

<p align="center">
  <img width="460" src="images/Quantumult%20X/4.jpg">
</p>

4. Goto records page, you will find petkit http debug records, find the one request url ends with "discovery/device_roster".

    _note: if you're unable to find this request, please make sure your Petkit App is not running in background and start from step 1 again.
    when tried several times, and still cannot find this request, please goto [[issues|https://github.com/elfive/homebridge-petkit-feeder-mini/issues]] to find solutions or [[submit an issue|https://github.com/elfive/homebridge-petkit-feeder-mini/issues/new/choose]]._

<p align="center">
  <img width="460" src="images/Quantumult%20X/5.jpg">
</p>

1. In the http request dsetail page, you will find your own X-Session value and other request headers.

    _It's recommend that you enter all your headers in the plugin setting(Except Host)_

<p align="center">
  <img width="460" src="images/Quantumult%20X/6.jpg">
</p>

6. Scroll down, click JSON Viewer, you'll able to retrieve all the device information of your device, include deviceId and deviceType.
    - deviceID locate at: result->devices->data->id, which should be a 6-digit number.
    - deviceType locate at: result->devices->data->type, for Petkit feeder mini, it's `FeederMini`.