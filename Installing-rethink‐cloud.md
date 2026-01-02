# So, you want to de-cloud your ThinQ appliance?

rethink-cloud is a Node.js-based server which translates the ThinQ protocol into simple MQTT messages (compatible with [HomeAssistant](https://www.home-assistant.io/integrations/mqtt) wherever possible). It runs in your local network and pretends (to your appliances) to be the ThinQ cloud.

The software has been tested only by a handful of users, so consider it experimental.

You will need:

- a basic understanding of networking, specifically the ability to redirect connections within your network
- a Linux server to host `rethink-cloud`
- a MQTT broker (for example mosquitto)
- a Linux computer with Wi-Fi for initial setup
- a [supported](Home#Home-Appliances) ThinQ appliance for the best experience, or an unsupported one if you are willing to work on [adding support](Supporting-new-devices) for it :) Note that the [bridge](Bridge) utility works with unsupported appliances too!
- [HomeAssistant](https://www.home-assistant.io/) - not required, but rethink-cloud will not be very useful on its own.

Note that rethink-cloud replaces the original ThinQ cloud (from the POV of your appliance). This means that after configuring your appliance for rethink, it will not communicate with the official services until its Wi-Fi configuration is reset again.

**UPDATE** the newly introduced "bridge" utility allows a rethink-provisioned device to communicate with the official cloud & app. See [the wiki page](Bridge) for details.

## Step 1: install rethink-cloud


```
$ git clone https://github.com/anszom/rethink
$ cd rethink/rethink
$ npm install
$ npm run build
```

## Step 2: configuration

Edit the `config.json` file. The important parts have been marked in the example below with XXXXXXXXXXXX and YYYYYYYYYYY. The remaining parts can be left as default.

```
{
	"hostname": "XXXXXXXXXXXX",

	"homeassistant": {
		"mqtt_url": "YYYYYYYYYYY",
		"discovery_prefix": "homeassistant",
		"rethink_prefix": "rethink",
	},

	"ca_key_file": "ca.key",
	"ca_cert_file": "ca.cert",
	"https_port": 4433,
	"mqtts_port": 8884,
	"mqtt_port": 1884
}
```

1. Substitute XXXXXXXXXXXX with the hostname of the server hosting rethink-cloud. This must be a DNS name resolvable from your local network. You may keep the default if you configure `rethink.lan` to resolve to the right address.
**NOTE**: names resolved by mDNS (commonly: `something.local`) will NOT work, as the WiFi module doesn't have an mDNS resolver. 
2. Substitute YYYYYYYYYYY with the IP/port of your MQTT broker. rethink-cloud hosts a separate private MQTT broker for the appliances, but it is not meant to be used by other clients (except for development and/or debugging).
3. Note that the https port is configured as 4433 instead of the default 443 to avoid permission issues. You may change it to 443 if you know what you're doing.

## Step 3: redirecting connections

During initial setup, the appliance will try to connect to `common.lgthinq.com:443`. You will need to redirect the connection to reach your `rethink-cloud` instance. Any method is acceptable, I've placed a fake DNS record to redirect the connections to my local IP, and used iptables to change the port:
```
$ iptables -t nat -I PREROUTING -d <my local ip> -p tcp --dport 443 -j REDIRECT --to-port 4433
```

## Step 4: start the server

Manually:
```
$ npm run start
Rethink cloud ready
During setup, please ensure that connections to common.lgthinq.com:443 are redirected to rethink.lan:4433
HA mqtt connection established

```

Startup scripts are left as an exercise for the reader. Contributions are welcome :)

## Step 5: configure your device

WARNING: the modem (the wi-fi module in the appliance) doesn't clear its settings entirely when reconfiguring. I've taken precautions
to ensure that setting up your appliance with `rethink` doesn't impact its abilities to work with the official cloud. **However, you 
proceed at your own risk**

1. Download the `rethink` repo on your Wi-Fi-capable Linux machine.
2. Enter wifi setup mode on your device (for the AC it's a two-key combo on the remote)
3. Connect to the Wi-Fi network offered by the device (see [here](SetupProtocol) for details)
4. Run `npx tsx rethink-setup.ts 192.168.120.254 YOUR_SSID YOUR_PASSWORD`
5. In case of the AC, it should beep several times, afterwards it will connect to your Wi-Fi network and `rethink-cloud`, assuming that you've configured everything correctly

The expected output of `rethink-cloud` will look like this:
```
Rethink cloud ready
During setup, please ensure that connections to common.lgthinq.com:443 are redirected to rethink.lan:4433
HA mqtt connection established
common.lgthinq.com /route
rethink.lan /route/certificate
rethink.lan /route/certificate?name=common-server
rethink.lan /device/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX/certificate
rethink.lan /route/certificate
rethink.lan /route/certificate?name=aws-iot
clip/provisioning/devices/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX { ... }
```

If the output stops at `common.lgthinq.com /route`, re-check if the hostname you specified in [config.json](#step-2-configuration) is a proper DNS name.

## Step 6: done!

At this point, the device should automatically connect to your `rethink` instance, the IP/port redirections will not be needed unless you need to reconfigure your appliance.

If you want the device to be visible on the ThinQ app as well, you may try the experimental [bridge](Bridge) feature. At some point it may get merged into the main rethink-cloud server.

Enable HomeAssistant's MQTT integration and point it to your MQTT server - if you haven't done it already. If the device is supported by `rethink`, HA should automatically discover the appliance.

![rethink-HA](https://github.com/anszom/rethink/assets/7973125/02b56778-209d-42d9-b3a0-01f590dfb1ee)
