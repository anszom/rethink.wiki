Welcome to the rethink wiki!

This wiki aims to document the LG ThinQ device ecosystem.

# Quick start

Follow the [installation instructions](Installing-rethink‐cloud)

# Contributing

Want to add support for an appliance that isn't listed below? See the [guide to adding support for a new device](Adding-support-for-a-new-device).

# Home Appliances

- [LG DualCool Standard Wall-mounted Air Conditioner](Appliance%3ARAC_056905_WW) - mostly supported
- [LW1823HRSM, Smart Window Air Conditioner](Appliance%3AWIN_056905_WW) - mostly supported
- [LF29H8330S, Standard-Depth 4-Door French Door Refrigerator](Appliance%3A2REF11EIDA__4) - preliminary support,
- [GSJV71PZTE, LG Side by Side Refrigerator](Appliance%3A2RES1VE61NFA2) - work in progress,
- [Washing Machine (name unknown)](Appliance%3AY_V8_Y___W.B32QEUK) - preliminary support,
- [F2J7HG1W, Washing Machine](Appliance%3AWTDN3) - mostly supported,
- [F4WV709P1E, Front-Loading Washing Machine](Appliance%3AF_V8_Y___W.B_2QEUK) - preliminary support
- [W4WR70E61, Washer/Dryer Combo](Appliance%3AY_V8_F___W.B_2QEUK) - mostly supported
- [WH20STR2.FA Water Heater](Appliance%3AWHT_056905_WW) - [not yet supported](https://github.com/anszom/rethink/issues/21),
- [RHX5009NHB, Heat Pump Dryer](Appliance%3ASDH_GVX5_6211) - high level of support

# Modules

- [LCW-007](LCW-007)
- [LCWB-001](LCWB-001)
- [LCW-004](LCW-004)

# Communications overview

![ThinQ communications diagram](https://github.com/user-attachments/assets/068eb3af-3e83-44fe-9916-3c1a51a7089c)

There are two known major versions of the ThinQ platform: Thinq1 and Thinq2. They differ in low-level details, but
the general communications scheme stays the same.

During normal operation, the [ThinQ App](PieceOfCrapp) communicates only with LG's cloud services.

During device setup, the app connects to a SoftAP exposed by the wi-fi module and communicates with a special [setup protocol](SetupProtocol). The app provides the Wi-Fi credentials and other information to the module. After this setup (or "provisioning") is completed, the module stores the information in persistent memory and communicates with the cloud ([thinq1](Thinq1CloudProtocol) or [thinq2](Thinq2CloudProtocol)) exclusively (no listening ports are opened) until the user resets the module using an appliance-specific sequence.

# Legal-ish notice

LG ThinQ is likely a registered trademark, or whatever, I don't care. The name is used here for identification purposes only. I'm not in any way affiliated with LG.
