A collection of ESPHome devices and components.  

I'm sharing these

The following devices are supported:
* [Sonoff](https://sonoff.tech/product/smart-wall-switches/tx-ultimate/) T5 (TX Ultimate)
* [Athom](https://www.athom.tech/blank-1/esphome-au-plug) Smart Plug V2



## Secrets you need to know (or at least define)
You will need your own secrets.yaml file.  It will need to define the following, hopefully obvious, items:
* wifi_ssid
* wifi_password
* domain
* gateway
* subnet
* dns
* ap_password
* api_encryption_key
* mqtt_broker
* mqtt_user
* mqtt_password
* timezone
* latitude
* longitude

These are all required in the [packages/device.base.yaml](/TomOSmith/esphome/blob/main/packages/device.base.yaml) configuration.  If you're playing with this I assume you can figure out what you might want to change or remove.
