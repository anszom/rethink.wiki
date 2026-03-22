# Bridge mode

Rethink server now includes a built-in "bridge" mode, which allows selected devices to be "bridged" to the official services. This may serve two purposes:
1. The device may be controlled both via rethink/HomeAssistant and the official LG app
2. The communications triggered by the offical app can be observed and reverse-engineered.

## Usage

### Preqrequisites

First, the `rethink-cloud` server needs to be installed, and the device must complete the provisioning process. See the [installation guide](Installing-rethink%E2%80%90cloud) for details.

Note that the provisioning process appears to be common between various ThinQ devices, and so it may actually work even if the device isn't supported by rethink.

**Important**: you will need to know the "deviceType" of the device. This is usually a 3-digit number, it will be printed out during the provisioning process (Thinq2).

After you complete provisioning, you should see your device in the management panel:

<img width="462" height="104" alt="image" src="https://github.com/user-attachments/assets/c29939cb-25d6-4217-8685-b14789c1a469" />

### ThinQ login

Note that this needs to be done only once, even if you have multiple devices.
Open the management interface and select the "Log into your account" button.

<img width="244" height="93" alt="image" src="https://github.com/user-attachments/assets/e272b0f8-d430-4504-8228-2da8c908bd3b" />

You will need to enter the country code matching your LG account, then click "Log in"

<img width="427" height="232" alt="image" src="https://github.com/user-attachments/assets/d4230938-92f4-430e-b18f-0d136afc2c6e" />

At this point, a pop-up window will open. You may need to unblock it in your browser. Continue the login process on the LG login page.

<img width="296" height="387" alt="image" src="https://github.com/user-attachments/assets/cd816e46-bc0a-475b-a07c-58f9f50e8e9b" />

The login process will complete with a blank page. Copy its URL.

<img width="268" height="106" alt="image" src="https://github.com/user-attachments/assets/e4008208-009f-4fdf-8eac-4123f306bd6e" />

And paste into the rethink panel.

<img width="421" height="228" alt="image" src="https://github.com/user-attachments/assets/d2ea62f3-40e6-40b4-8f67-1d941cdbf95f" />

Finally, click continue. If everything goes well, you should see "Status: Ok".

### Device setup

Simply toggle the big switch in the "Bridge" column. For Thinq2 devices, you will need to enter the deviceType now:

<img width="334" height="160" alt="image" src="https://github.com/user-attachments/assets/bfc83720-97a7-486f-b43b-dcad29f421f0" />

A series of "toast" notifications will report on the registration process.

<img width="193" height="181" alt="image" src="https://github.com/user-attachments/assets/484e9374-71ab-4f8b-8618-ff2a1d92b0ac" />

You can now open the ThinQ app to verify that the connection was successful.

## Saved data

The bridge mode needs to store your account & your devices' authentication data. The storage location is specified in the configuration file, by default it's the `state` directory.
