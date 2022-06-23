1. Configure On your PC/Mac

    Launch Charles, goto Proxy->Proxy Settings->HTTP Proxy,

    set a proxy listen port(e.g. 8888), and enable transparent HTTP proxying.

<p align="center">
  <img width="460" src="images/Charles/1.jpg">
</p>

2. Configure On your Phone

    Goto Settings->WLAN->"i" icon->Configure Proxy,

    setup a Manual proxy type, enter the PC/Mac IP address and the proxy listen port you set early(e.g. 8888).

<p align="center">
  <img width="300" src="images/Charles/2.jpg">
  <img width="300" src="images/Charles/3.jpg">
  <img width="300" src="images/Charles/4.jpg">
</p>

3. Start recording

    Click the start recording icon on the toolbar, and select allow incoming connection

<p align="center">
  <img width="460" src="images/Charles/5.jpg">
</p>
<p align="center">
  <img width="460" src="images/Charles/6.jpg">
</p>

4. Launch Petkit App, click your petkit feeder device and then click settings icon on the top right corner. 
5. Stop recording

    Click the start recording icon on the toolbar.

6. Goto Sequence page, you will find petkit http request and response records, find the one request url ends with "discovery/device_roster".

    _note: if you're unable to find this request, please make sure your Petkit App is not running in background and start from step 1 again.
    when tried several times, and still cannot find this request, please goto [[issues|https://github.com/elfive/homebridge-petkit-feeder-mini/issues]] to find solutions or [[submit an issue|https://github.com/elfive/homebridge-petkit-feeder-mini/issues/new/choose]]._

7. In the http request Contents->Headers page, you will find your own X-Session value and other request headers.

    _It's recommend that you enter all your headers in the plugin setting(Except Host)_

<p align="center">
  <img width="460" src="images/Charles/7.jpg">
</p>

8. In the JSON/JSON Text page, you'll able to retrieve all the device information of your device, include deviceId and deviceType.
    - deviceID locate at: result->devices->data->id, which should be a 6-digit number.
    - deviceType locate at: result->devices->data->type, for Petkit feeder mini, it's `FeederMini`.