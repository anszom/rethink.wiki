# So, you want to de-cloud your ThinQ appliance?

rethink-cloud is a Node.js-based server which translates the ThinQ protocol into simple MQTT messages (compatible with [HomeAssistant](https://www.home-assistant.io/integrations/mqtt) wherever possible). It runs in your local network and pretends (to your appliances) to be the ThinQ cloud.

The software has been tested only by a handful of users, so consider it experimental.

You will need:

- a basic understanding of networking, specifically the ability to redirect connections within your network
- a Linux server to host `rethink-cloud`
- a MQTT broker (for example mosquitto)
- an Android device or a Linux computer with Wi-Fi for initial setup
- a [supported](Home#Home-Appliances) ThinQ appliance for the best experience, or an unsupported one if you are willing to work on [adding support](Supporting-new-devices) for it :) Note that the [bridge](Bridge) utility works with unsupported appliances too!
- [HomeAssistant](https://www.home-assistant.io/) - not required, but rethink-cloud will not be very useful on its own.
- [Docker](https://docker.com/) - optional

Note that rethink-cloud replaces the original ThinQ cloud (from the POV of your appliance). This means that after configuring your appliance for rethink, it will not communicate with the official services until its Wi-Fi configuration is reset again.

**UPDATE** the newly introduced "bridge" mode allows a rethink-provisioned device to communicate with the official cloud & app. See [the wiki page](Bridge) for details.

## Step 1: install rethink-cloud

### Option A: Manual installation

```
$ git clone https://github.com/anszom/rethink
$ cd rethink
$ npm install
$ npm run build
```

### Option B: Docker-based setup

TODO: write better instructions

```
docker run -d --name rethink --restart unless-stopped --network host -v $(pwd)/rethink-docker-config:/app/data ghcr.io/anszom/rethink:dev
```

or docker-compose.yml:

```
services:
  rethink:
    container_name: rethink
    image: ghcr.io/anszom/rethink:dev
    restart: unless-stopped
    volumes:
      - ./data:/app/data
    network_mode: host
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
	"mqtt_port": 1884,
	"thinq1_https_port": 46030,
	"thinq1_port": 47878,
	"management_port": 44401,

	"bridge": {
		"storage_path": "./state"
	},

	"log": [ "status", "incoming", "HTTPS", "publish", "MGMT" ]

}
```

1. Substitute XXXXXXXXXXXX with the hostname of the server hosting rethink-cloud. This must be a DNS name resolvable from your local network. You may keep the default if you configure `rethink.lan` to resolve to the right address.
> [!NOTE]
> names resolved by mDNS (commonly: `something.local`) will NOT work, as the WiFi module doesn't have an mDNS resolver. 
2. Substitute YYYYYYYYYYY with the IP/port of your MQTT broker. rethink-cloud hosts a separate private MQTT broker for the appliances, but it is not meant to be used by other clients (except for development and/or debugging).
3. Note that the https port is configured as 4433 instead of the default 443 to avoid permission issues. You may change it to 443 if you know what you're doing.
4. The server will expose a management interface on the port specified by `management_port`.
> [!CAUTION]
> **Anyone connecting to this port will be able to manage the rethink instance.** Use your firewall to limit access as needed. Removing the `management_port` setting will disable the management interface.

## Step 3: start the server

Manually:
```
$ npm run start
Rethink cloud ready
During setup, please ensure that connections to common.lgthinq.com:443 are redirected to rethink.lan:4433
HA mqtt connection established

```

Startup scripts are left as an exercise for the reader. Contributions are welcome :)

TODO: docker instructions

You can connect to the port specified `management_port` to verify that the server is running.

## Step 4: redirecting connections

During initial setup, the appliance will try to connect to `common.lgthinq.com:443`. You will need to redirect the connection to reach your `rethink-cloud` instance. Any method is acceptable, I've placed a fake DNS record to redirect the connections to my local IP, and used iptables to change the port:
```
$ iptables -t nat -I PREROUTING -d <my local ip> -p tcp --dport 443 -j REDIRECT --to-port 4433
```

> [!WARNING]
> this DNS redirect will interfere with the "bridge mode", so make sure that outgoing requests from the `rethink` instance are not affected, or remove the redirect after the setup phase.

> [!WARNING]
> If using DNS redirects, make sure to set a non-zero time-to-live value. The modem firmware doesn't handle zero TTL values properly.

## Step 5: configure your device

WARNING: the modem (the wi-fi module in the appliance) doesn't clear its settings entirely when reconfiguring. I've taken precautions
to ensure that setting up your appliance with `rethink` doesn't impact its abilities to work with the official cloud. **However, you 
proceed at your own risk**

### Option A: using an Android device

1. Download the [companion app](https://github.com/anszom/rethink-setup-android/releases).
2. Connect to your home Wi-Fi run "check DNS redirection". If any problems appear, revisit steps 1-4.
3. Select "provision a device", enter your home Wi-Fi credentials and tap "next"
4. Connect to the Wi-Fi network offered by the device (see [here](SetupProtocol) for details)
5. The "start setup" button should activate, tap it to proceed with the provisioning.
6. In case of the AC, it should beep several times, afterwards it will connect to your Wi-Fi network and `rethink-cloud`, assuming that you've configured everything correctly

### Option B: using a Linux PC

1. Download the `rethink` repo on your Wi-Fi-capable Linux machine. This needs to be done manually even if you are using docker to run the server!
2. Enter wifi setup mode on your device (for the AC it's a two-key combo on the remote)
3. Connect to the Wi-Fi network offered by the device (see [here](SetupProtocol) for details)
4. Run `npx tsx rethink-setup.ts 192.168.120.254 YOUR_SSID YOUR_PASSWORD`
5. In case of the AC, it should beep several times, afterwards it will connect to your Wi-Fi network and `rethink-cloud`, assuming that you've configured everything correctly

### Option C: using the official LG app

This option is not recommended. Also, it works only with Thinq2 devices.

1. The `common.lgthinq.com` DNS redirect may interfere with the official APP, so disable it temporarily.
2. Download the LG ThinQ app, create an account, log in
3. Proceed through the steps for provisioning the devices to the official cloud. Just before connecting to the device's Wi-Fi, re-enable the `common.lgthinq.com` redirect

### either way:

For Thinq2 devices, the expected output of `rethink-cloud` will look like this:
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

> [!TIP]
> If the output stops at `common.lgthinq.com /route`, re-check if the hostname you specified in [config.json](#step-2-configuration) is a proper DNS name.

## Step 6: done!

At this point, the device should automatically connect to your `rethink` instance, the IP/port redirections will not be needed unless you need to reconfigure your appliance.

If you want the device to be visible on the ThinQ app as well, you may try the experimental [bridge](Bridge) feature.

Enable HomeAssistant's MQTT integration and point it to your MQTT server - if you haven't done it already. If the device is supported by `rethink`, HA should automatically discover the appliance.

![rethink-HA](https://github.com/anszom/rethink/assets/7973125/02b56778-209d-42d9-b3a0-01f590dfb1ee)
