- Brand name: Heat Pump Dryer
- Official model name: RHX5009NHB (the owner's manual covers the whole RHX5009\*\*\* series)
- ThinQ Model ID: `SDH_GVX5_6211`
- Platform: Thinq2

This is a 9 kg heat-pump tumble dryer for the EU market (DeviceType 202, protocolVer 7). It communicates with
the ["AABB" protocol](AABBProtocol), using its enveloped status format (class byte `0x30`).

Programme, option and error names follow the RHX5009\*\*\* owner's manual; the numeric codes are LG's own
indices from this model's modelJSON. Everything was checked against the appliance, both bridged to the LG
cloud and standalone, except the state and error values that were never seen.

# Status

## Status block

Status messages carry a 50-byte block. Multi-byte values are big-endian.

| byte | field | value |
|-|-|-|
|0|marker|always `0x0A`|
|1|dry level|see [dry level](#dry-level)|
|2|dry mode|see [dry mode](#dry-mode)|
|7-8|Delay End|minutes until the cycle **finishes** (3 to 19 h), while the Delay End [flag](#flags) is set|
|9-10|remaining time|minutes|
|11-12|initial time|minutes; for Timed Dry, the time set|
|13|state|see [states](#states)|
|14|previous state|the state the current one replaced|
|15|error|valid in state 5, see [errors](#errors)|
|16|stage|see [stages](#stages)|
|17-18|energy|Wh used by the current (or last) cycle, as the ThinQ app shows|
|19, 24, 26|flags|see [flags](#flags)|
|20|course|see [courses](#courses)|
|27|power|see below|

The dryer is on when byte 27 bit `0x80` is set **and** the state is non-zero: the bit latches at the first
power-on after the Wi-Fi module boots.

## Flags

| byte | bit | meaning |
|-|-|-|
|19|`0x04`|beep on|
|24|`0x08`|anti crease|
|24|`0x20`|drum light; the dryer also lights it for about 4 min at power-on, pause and cycle end|
|24|`0x40`|damp alert|
|26|`0x02`|asleep, see [sleep](#sleep)|
|26|`0x04`|auto-sensing course (`---` on the panel)|
|26|`0x08`|Delay End set|
|26|`0x10`|child lock|
|26|`0x20`|condenser cleaning|
|26|`0x40`|remote start, see [remote start](#remote-start)|

## States

Byte 13 holds LG's state index (modelJSON `state`, the table
[BDH_D30007_US](https://github.com/anszom/rethink/blob/master/cloud/devices/BDH_D30007_US.ts) uses too).
Seen on this model:

| value | state | notes |
|-|-|-|
|0|Off|also while asleep|
|1|Initial|on, idle|
|3|Pause||
|4|End||
|5|Error||
|7|Drying||
|8|Cooling|at the end of a cycle|
|9|Wrinkle care|see [below](#wrinkle-care)|
|14|Detecting|auto-sensing courses (e.g. Eco) estimating their time|
|17|Condenser clean|in Condenser Care, and by itself during drying|
|20|Allergy care|also while Drum Care runs|
|21|Condenser care|the Condenser Care course|

### Wrinkle care

- Follows Cooling when anti crease is on, with no End in between.
- The remaining time stays 1, and the tumbling (every 5 min, for up to 2 h) isn't reported.
- Opening the door powers the dryer off.

## Stages

Byte 16. Seen in two runs, so the meanings are inferred:

| value | stage |
|-|-|
|`02`|drying|
|`03`|about 80 % dry: the damp alert sounds|
|`04`|dry, by the sensor|
|`05`|finishing: condenser clean, cooling|
|`06`|Wrinkle care|
|`07`|finished|

Condenser Care goes `03`, `04`, `05`, `07`.

## Remote start

Byte 26 bit `0x40`.

- Set by arming it on the panel, and by the dryer itself for any cycle that starts, even from the panel
  (modelJSON `autoRemoteStart`).
- While it is set, a cycle can be started, paused and resumed remotely.
- Cleared at End, by power-off and by a pause on the panel; Wrinkle care keeps it. After a pause on the
  panel, a remote resume is therefore refused.

## Sleep

- 12 minutes after the last interaction the dryer falls asleep: state 0 with byte 26 bit `0x02` set. A
  real power-off leaves the bit clear. Remote start survives.
- About 100 s later the Wi-Fi module reconnects, and byte 27 bit `0x80` clears.
- Power ON (field `02` = `01`) wakes it, as does the app's `F02A0100`. Other writes are rejected.

## Courses

Byte 20 and field `0A`, in dial order:

| value | course | modelJSON |
|-|-|-|
|`0x07`|Cotton|NORMAL (the default course)|
|`0x19`|Eco|COTTONPLUS|
|`0x06`|Mixed Fabric|MIXFABRIC|
|`0x05`|Easy Care|EASYCARE|
|`0x0B`|Wool|WOOL|
|`0x08`|Activewear|SPORTWEAR|
|`0x0A`|Download Cycle|the downloaded course (Delicates by default)|
|`0x02`|Towels|TOWELS|
|`0x10`|Allergy Care|ALLERGYCARE|
|`0x15`|Timed Dry|TIMEDRY (20 to 180 min)|
|`0x26`|TurboDry|TURBODRY|
|`0x1C`|AI Dry|AI_COURSE|
|`0x12`|Condenser Care|CONDENSERCARE; a button hold, hidden in the app, accepted remotely|
|`0x13`|Drum Care|TUBCLEAN; a button hold|

What each course accepts (modelJSON `selectable`, matching the manual):

| course | dry level | dry mode | damp alert |
|-|-|-|-|
|Cotton|Iron / Cupboard / Extra|Turbo (fixed)|yes|
|Eco|Iron / Cupboard / Extra|Efficiency (fixed)|yes|
|Mixed Fabric|Iron / Cupboard / Extra|Efficiency / Turbo|yes|
|Easy Care|Iron / Cupboard|Efficiency / Turbo|yes|
|AI Dry, TurboDry|Cupboard (fixed)|Turbo (fixed)|no|
|Wool, Activewear|none|Efficiency (fixed)|no|
|Timed Dry, Allergy Care, Towels|none|Turbo (fixed)|no|

Anti crease can be selected for every drying course.

## Dry level

Byte 1 and field `1E`:

| value | dry level |
|-|-|
|`0`|none (the course has no dry level)|
|`1`|Iron|
|`3`|Cupboard|
|`5`|Extra|

## Dry mode

Byte 2 and field `1F`. Each course remembers its own.

| value | dry mode |
|-|-|
|`2`|Efficiency|
|`3`|Turbo|

## Errors

Byte 15, LG's error index (modelJSON `error`):

| value | panel | manual |
|-|-|-|
|1, 2, 4|tE1, tE2, tE4|Temperature sensor error|
|14|OE|Drain pump error|
|15|drN|Empty water (container full)|
|16|dE1|Door error (the door is open)|
|18|IF|None lint filter error|
|20|F1|Temperature error|
|21, 22|LE2, AE|Compressor error|
|31|LE1|Motor locked error|
|38|dE4|Door error (door switch detection)|
|43|dE2|(not in the manual)|
|44|PS|Power error|
|55|CC|Condenser cover error|

# Messages

The packets are shown without the AA..BB framing. Status messages use the long framing (`AA FF …`), whose
16-bit checksum leaves one extra byte at the end of the contents.

## Device to cloud

### Status

`30 0A [len16] [seq16] .. .. .. [EB/EC] [inner len16] [blocks]`

- `EB` with inner length `0x0032`: one [status block](#status-block), the reply to the status request.
- `EC` with inner length `0x0064`: two blocks, the previous state and then the **current** one (unlike
  the EU washers, the current block is the last).

Example (`EC`, Eco started on the panel; whitespace added for clarity):

```
300A0076000AD4000100EC0064
0A030200001900000000640064010000000000001900008F2000048005000000000000000000000000000000000000000000
0A0302000019000000006400640E0100000000001900008F0000448005000000000000000000000000000000000000000000
1D
```

(the last byte is the extra checksum byte of the long framing)

### Field write echo

`30 E6 00 02 01 FF [n]`, then `[field][status]` for each field of a [field write](#field-write), then a
status block.

| status | meaning |
|-|-|
|`00`, `10`|applied|
|`11`|unchanged|
|`03`, `14`|rejected: the dryer is asleep|
|`06`|start refused: remote start is not armed (the course is still set)|
|`13`|pause refused: nothing is running|
|`17`|start refused: a cycle is already running (it carries on)|

### Events

`30 0A … 01 03 …` records carry the event code twice, then the course, the [stage](#stages), the minutes
since the last start or resume and the remaining time. Not needed for operation.

| code | event |
|-|-|
|`11`|power on|
|`01`|start|
|`0C`|pause|
|`0D`|resume|
|`06`|stage `03`, the damp alert moment|
|`07`|stage `04`|
|`08`|stage `05`|
|`09`|stage `06` or `07`|
|`0B`|programme finished|
|`10`|door opened|
|`0A`|Wrinkle care ended by opening the door|
|`0E`|power off, with the cycle's energy|
|`12`|condenser flush: in pairs every 3–4 min during Condenser clean, and 5 min after each start or resume|

### Diagnostics

`30 0A … 01 02 …` every 5 minutes while running: course, stage, minutes, remaining time and sensor
samples. Not decoded.

### Energy statistics

`30 3E [delta16] [total16] [seq]` every 15 minutes while running: Wh used in the last 15 minutes, Wh used
so far in the cycle (the same total as status bytes 17-18) and a counter from 1, as on the H11 dishwasher.

### Other

- `30 7F 04`: once after a start or resume, and on reconnect; see `F024120114` below.
- `30 72 00 xx`: `00` at the end of a cycle, `64` on an error. Not decoded.
- `30 00 xx 00`: acknowledgement of the cloud's `F0xx` message.

## Cloud to device

### Status request

`F0ED1121010000001800`, the family-wide status request; answered with an `EB` status message.

### Field write

`F0E5 00 02 01 FF [n] [field][value]…`: a count, then (field, value) pairs.

| field | size | meaning |
|-|-|-|
|`02`|1|power: `01` on, `00` off|
|`03`|1|run: `01` start, `02` pause, `03` resume|
|`0A`|1|course, see [courses](#courses)|
|`1F`|1|dry mode, see [dry mode](#dry-mode)|
|`1E`|1|dry level, see [dry level](#dry-level)|
|`34`|1|damp alert: `01` on, `00` off|
|`0F`|1|anti crease: `01` on, `00` off|
|`70`|2|Timed Dry time, minutes|
|`3F`|1|unknown, always `00`|
|`7F`|2|unknown, always `0000`|

A start needs [remote start](#remote-start) and an awake dryer. The ThinQ app sends the course with the
start command and, when options were changed, all of them at once:

```
F0E5000201FF 09 0A07 1F03 1E01 3400 3F00 0F00 700000 7F0000 0301
```

A shorter write works too, e.g. Mixed Fabric with Efficiency, Extra and anti crease:

```
F0E5000201FF 05 0A06 1F02 1E05 0F01 0301
```

Pause is `F0E5000201FF 01 0302`, resume `F0E5000201FF 01 0303`.

### Other

- `F024120114`: the cloud's answer to `30 7F 04`. The cycle has already started by then; the dryer
  acknowledges it (`30 00 24 00`). Without the cloud nothing answers, and the dryer carries on.
- `F02A0100`: the app's wake-up, see [sleep](#sleep).
- `F066…` and `F00B…`: the cloud's replies at power-on; not needed for operation.
