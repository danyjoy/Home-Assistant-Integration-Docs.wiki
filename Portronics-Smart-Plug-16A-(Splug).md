This is a smart plug which has a maximum current rating of 16A. This device uses Wi-Fi for communication and can be controlled out of the box using either **Portronics SmartHome** ([android](https://play.google.com/store/apps/details?id=com.portronics) | [iOS](https://apps.apple.com/us/app/id1592634300)) or **Smart Life** ([android](https://play.google.com/store/apps/details?id=com.tuya.smartlife) | [iOS](https://apps.apple.com/us/app/smart-life-smart-living/id1115101477)).

Here is an Amazon link in case you don't own one -> [Buy Now 😁](https://amzn.to/3VaAF96) (Psst.. Affiliate Link)

This device is basically a Tuya device, meaning, you can control it using the [Tuya Integration](https://www.home-assistant.io/integrations/tuya/) inside HA. **You are required to install the **Smart Life** ([android](https://play.google.com/store/apps/details?id=com.tuya.smartlife) | [iOS](https://apps.apple.com/us/app/smart-life-smart-living/id1115101477)) app for this to work** (because we need **_User Code_** from the app for this integration).

# Portronics Smart Plug 16A (Splug) (Tuya Integration) (Cloud Based)

Since we are using Tuya directly, we need an active internet connection for this to work. We'll look into making this local by using tuya-local or localTuya. 

We'll get into the integration right away!!

Prerequisites:
* Portronics Smart Plug 16A (Splug)
* **Smart Life** ([android](https://play.google.com/store/apps/details?id=com.tuya.smartlife) | [iOS](https://apps.apple.com/us/app/smart-life-smart-living/id1115101477)) app
* Home Assistant instance
