<h1 align="center">homebridge-unifi-led-control</h1>

<p align="center">
  Adds UniFi device LED control to HomeKit via Homebridge.
</p>

<!-- BADGES:START -->
<p align="center">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/7onnie/homebridge-unifi-led-control"></a>
  <a href="https://buymeacoffee.com/7onnie"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black"></a>
</p>
<!-- BADGES:END -->

> [!NOTE]
> Fork of [misenhower/homebridge-unifi-led-control](https://github.com/misenhower/homebridge-unifi-led-control).

For devices that support it (such as the FlexHD), you can also control the brightness and color of the LEDs.

## Configuration

Use the settings UI in Homebridge Config UI X to configure your controller URL and account details, or manually add the following to the platforms section of your config file:

```js
{
  "platforms": [
    {
      "platform": "UniFiLedControl",
      "name": "UniFi",
      "url": "https://CONTROLLER_ADDRESS:8443",
      "username": "YOUR_USERNAME",
      "password": "YOUR_PASSWORD"
    }
  ]
}
```

Note that by default the controller runs on port 443 instead of 8443 for UDM devices.
