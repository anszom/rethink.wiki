Welcome to the rethink wiki!

This wiki aims to document the LG ThinQ device ecosystem.

# Home Appliances

- LG DualCool Standard Wall-mounted Air Conditioner comes equipped with an [LCW-007](LCW-007) module, called "modem" in the firmware.

# Modules

- [LCW-007](LCW-007)

# Communications overview

![rethink drawio](https://github.com/anszom/rethink/assets/7973125/48e6eecd-e77b-43ed-83dd-230b274fe967)

Normally, the [ThinQ App](PieceOfCrapp) communicates only with LG's cloud services (I haven't investigated this part). 

During device setup, the app connects to a SoftAP exposed by the wi-fi module and communicates with a special [setup protocol](SetupProtocol). The app provides the Wi-Fi credentials and other information to the module. After this setup (or "provisioning") is completed, the module stores the information in persistent memory and [communicates with the cloud](CloudProtocol) exclusively (no listening ports are opened) until the user resets the module using an appliance-specific sequence.

# Legal-ish notice

LG ThinQ is likely a registered trademark, or whatever, I don't care. The name is used here for identification purposes only. I'm not in any way affiliated with LG.
