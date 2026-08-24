ThinQ1 is the older generation of the LG ThinQ platform (e.g. the [WTDN3](Appliance%3AWTDN3) washer). Devices communicate using an XML/JSON hybrid protocol over two separate connections, both HTTPS - there is no MQTT involved at all, unlike [ThinQ2](Thinq2CloudProtocol).

# Two hostnames: setup vs. ongoing communication

This is the single most common trip-up for ThinQ1 setup, so it's worth stating plainly up front: **the device talks to a different hostname for ongoing communication than the one used for [setup/provisioning](SetupProtocol%3AXML)**, and that ongoing hostname isn't fixed - it's not hardcoded in firmware, and it isn't a rethink-specific name either.

- `common.lgthinq.com` — used only during the one-time setup/provisioning process (shared with ThinQ2). This is the hostname documented in the [installation guide](Installing-rethink%E2%80%90cloud#step-4-redirecting-connections).
- During setup, the [`apinfo`](SetupProtocol%3AXML#apinfo) command sent to the device includes a `regionalCode` field. The device derives its ongoing-communication hostname from it, as `<regionalCode>.lgthinq.com`. A real LG account gets assigned a real region (e.g. `eic`), so a normally-provisioned device reports to `eic.lgthinq.com` and so on.
- `rethink-setup.ts` deliberately sends the literal string `rethink` as `regionalCode` (see the comment right above it in the source), specifically so a rethink-provisioned device ends up talking to `rethink.lgthinq.com` - a predictable, made-up hostname that will never collide with any real LG region. That's *why* `rethink.lgthinq.com` is the one to redirect in this project's setup instructions, not because it's some protocol-level constant.

Practically: if you provisioned the device with `rethink-setup.ts` (or the Android companion app, which does the same substitution), redirect `rethink.lgthinq.com` for ongoing traffic, in addition to the `common.lgthinq.com` redirect needed for setup itself. If you've redirected `common.lgthinq.com` and provisioning succeeds, but the device never appears to report anything afterward, this is the thing to check.

# The two connections

## HTTPS API (port 46030 by default)

A conventional request/response HTTPS API, handled in [`cloud/thinq1/http.ts`](https://github.com/anszom/rethink/blob/master/cloud/thinq1/http.ts). Requests are XML bodies at `POST /lgehadm/api/...` paths (and a couple of `/api/...` ones), wrapped in an `<lgedmRoot>` envelope; responses follow the same shape. Every handled request carries `x-lgedm-deviceid` as a header **except** `/lgehadm/report/diagmon`, which - unlike every other endpoint - puts the device id inside the body instead, as `Report.devId`.

Known endpoints (this list grows as more devices get added; anything not listed here silently falls through to a generic empty-JSON fallback in `rethink-cloud.ts`, so it's easy to miss traffic that's actually happening if you're not watching the `HTTPS` log topic):

- `/lgehadm/api/Device/TotalDeviceInfoSvc` — sent on every connect; carries the device's model name, used to look up its `modelJson` (see [Adding support for a new device](Adding-support-for-a-new-device#thinq1-devices)) and register it with the matching device class.
- `/lgehadm/api/Grid/PowerSavingInfoSvc`, `/lgehadm/api/Rtos/FWInfoSettingSvc`, `/lgehadm/api/Rtos/ContentsVerSvc` — connect-time handshake calls. Acked generically; not fully understood yet.
- `/lgehadm/report/diagmon` — out-of-band reports that don't fit the periodic monitoring socket below (e.g. per-cycle energy usage on washers). `diagMonData` is base64 of either a plain string or an XML blob, which may itself contain further base64-encoded fields.
- `/api/product/sendPushMessage` — the device's own push-notification channel (`messageCode`/`langCode`), likely the source of "cycle complete" / error events.

## Persistent monitoring socket (port 47878 by default)

A raw TLS socket the device keeps open indefinitely, framed with a 4-byte big-endian length prefix followed by a JSON payload (see [`util/length_prefixed_frame.ts`](https://github.com/anszom/rethink/blob/master/util/length_prefixed_frame.ts)). Every message - both directions - has the shape:

```
{"Header":{"x-lgedm-deviceId":"XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"},"Body":{...}}
```

`Body` is one of:

- **A command/notification**, `{"CmdWId":"<id>","Cmd":"...","CmdOpt":"...",...}` - `CmdWId` is an arbitrary id the sender expects echoed back in the ack.
- **An ack**, `{"CmdWId":"<id>","ReturnCode":"0000"}` - sent by whichever side didn't originate the message. Any `Body` without a `ReturnCode` field expects one of these in response.

The cloud subscribes the device to periodic status reports with:

```json
{"Cmd":"Mon","CmdOpt":"Start"}
```

after which the device pushes its full status roughly once a second as a `Format:"B64"` binary blob:

```json
{"CmdWId":"n-<deviceId>","ReturnCode":"0000","Format":"B64","Data":"<base64 of the raw status bytes>"}
```

The byte layout of `Data` is model-specific and described by `modelJson`'s `Monitoring.protocol` (see below) - it is **not** part of the wire protocol itself.

Commands to the device (`Cmd:"Control"`) follow the same envelope, e.g. starting a cycle on a washer:

```json
{"CmdWId":"<id>","Cmd":"Control","CmdOpt":"Operation","Value":"Start","Format":"B64","Data":"<base64 of a course-parameter byte array>"}
```

Again, the exact command names, and the shape of any `Data` payload, are model-specific - see `modelJson`'s `ControlWifi.action` for what's actually defined for a given model, and don't assume a command exists on your device just because another model has it.

# modelJson: the model-specific spec

Unlike [TLV](TLVProtocol)/[AABB](AABBProtocol) devices - where the field layout has to be reverse-engineered from captured packets - ThinQ1's per-model byte layout, enums, and command definitions are described by a JSON document LG itself serves, called `modelJson`. See [Adding support for a new device § ThinQ1 devices](Adding-support-for-a-new-device#thinq1-devices) for how to fetch and use it. This is the single biggest workflow difference from ThinQ2 device support: for ThinQ1, you usually don't need to guess field meanings from traffic at all - you read them directly out of the spec, and use captured traffic mainly to *confirm* your reading of it (e.g. that a "documented" bit is actually set the way the spec implies) rather than to discover it from scratch.