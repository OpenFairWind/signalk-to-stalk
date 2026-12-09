# Configure

Plugin settings are managed in the Signal K plugin settings UI. The bundled WebApp is a read-only monitor; it does not write configuration, transmit arbitrary datagrams, or control an autopilot.

The runtime validates the same types, enumerations, numeric ranges, and string lengths exposed by the settings schema. Unknown or obsolete fields are rejected. A rejected replacement configuration does not stop the currently running instance; if a valid startup later fails while creating subscriptions or managers, the partial startup is cleaned up and the plugin remains stopped rather than running incompletely.

## Direct Datagram Conversions

Each direct conversion can be enabled independently:

- `0x10` apparent wind angle;
- `0x11` apparent wind speed;
- `0x50` latitude;
- `0x51` longitude;
- `0x52` speed over ground;
- `0x53` magnetic course over ground;
- `0x54` UTC time;
- `0x56` UTC date;
- `0x57` GNSS satellite count and horizontal dilution of precision;
- `0x99` compass variation.

Each direct conversion also has a minimum output interval (`<datagram>_throttle`) in milliseconds. Output is rate-limited on both edges: the first value after an idle interval is sent immediately, and any later values received inside the interval are reduced to the latest one, which is sent when the interval ends. The final output therefore always reflects the most recent accepted Signal K value. Set the interval to `0` to emit every accepted value change; updates arriving within 20 ms of each other (for example several paths carried by one Signal K delta) are still coalesced into one trailing sentence that uses all of the latest values. Stopping or reconfiguring the plugin cancels any pending trailing sentence.

Enable `0x10` and `0x11` together for apparent wind. Signal K apparent wind
angle is expressed in radians with negative values to port; SeaTalk `0x10`
uses a clockwise angle right of the bow in half-degree increments. Signal K
apparent wind speed is metres per second; SeaTalk `0x11` carries knots with one
decimal place. Values outside the representable SeaTalk range are rejected.

`0x57` requires both `navigation.gnss.satellites` and
`navigation.gnss.horizontalDilution`. Its four-bit SeaTalk satellite field can
represent at most 15; higher Signal K counts are encoded as 15, meaning 15 or
more satellites. HDOP is encoded in tenths.

`0x53` requires both `navigation.courseOverGroundTrue` and
`navigation.magneticVariation`. It is not sent until a variation value has been
received, and it is suppressed while either value is `null`; zero variation is
never assumed, because that would present true course as magnetic course.
Output resumes automatically with the next valid pair. Provide variation from a
trustworthy source (for example a GPS or WMM plugin) when enabling `0x53`.

`0x99` converts Signal K's east-positive magnetic variation in radians to
SeaTalk's west-positive signed whole degrees. It therefore depends on a
selected, trustworthy `navigation.magneticVariation` source.

## Waypoint Guidance

Enable waypoint guidance to manage SeaTalk commands `0x82` and `0x85` as one coherent feature.

Example:

```json
{
  "navigationToWaypoint": {
    "enabled": true,
    "updateIntervalMs": 1000,
    "maximumAgeMs": 5000,
    "calculationSkewMs": 1000,
    "bearingReference": "magnetic",
    "waypointNameFallback": "WP",
    "sendInvalidOnClear": false,
    "sendWaypointNameOnClear": false
  }
}
```

When a target is selected or advanced, the plugin emits:

1. `0x85` with bearing, range, and cross-track error from a coherent navigation solution.
2. `0x82` with the matching target identifier.

Subsequent calculation changes refresh `0x85` without repeatedly announcing `0x82`.
The manager prefers fresh `navigation.course.calcValues`, then supported legacy Great Circle/Rhumbline calculations, then local great-circle geometry from `navigation.position` and `navigation.course.nextPoint.position`. A previous-point position supplies signed XTE; direct-to guidance without a leg origin uses XTE zero because no physically meaningful lateral error exists. A new waypoint name is deliberately delayed until a coherent `0x85` can be sent, preventing an ST60 from associating the new name with absent or previous guidance.

When the target is cleared, periodic navigation output stops. No invalid `0x85` is emitted because older instruments can interpret a partial or invalid frame as an error. Sending a fallback `0x82` during clear is optional and disabled by default.

### Bearing Reference

`bearingReference` may be:

- `magnetic`: prefer magnetic bearing;
- `true`: use true bearing;
- `auto`: prefer magnetic and fall back to true.

In magnetic mode, if only true bearing and magnetic variation are available, the magnetic bearing is derived. If variation is unavailable, the true bearing is transmitted with the SeaTalk true-bearing flag instead of suppressing all waypoint guidance.

Navigation frames are rate-limited to the configured refresh interval. Invalid or out-of-range distance and cross-track values are suppressed so they cannot be interpreted as alarm-like data by connected instruments. The range check uses the rounded values that would be transmitted: distance must fit 409.5 nm (12-bit tenths) and XTE 40.95 nm (12-bit hundredths). Out-of-range values report `distance-out-of-range` or `cross-track-error-out-of-range`; any other encoder rejection reports `navigation-encoding-failed`.

`0x85` follows Thomas Knauf's layout `85 X6 XX VU ZW ZZ YF 00 yf`. The 12-bit XTE and distance fields are each split into a low nibble (`X`, high nibble of `ZW`) followed by the high byte (`XX`, `ZZ`); for example XTE 2.61 nm (`0x105`) is `56 10`. Releases before 2.1.1 sent these nibbles in the wrong order. `F` is always `5` (display XTE, distance, and bearing without Track Control Mode).

### Stale Data

`maximumAgeMs` applies both when guidance is first established and to later refreshes. Unchanged values may be retained and refreshed only while every required calculation remains within that finite age. `calculationSkewMs` (default 1000 ms) prevents a frame from mixing distance, cross-track error, and bearing updates from different calculation cycles. Stale or incoherent snapshots suppress `0x85` and recover automatically when fresh, coherent values arrive.

Canonical `navigation.course.calcValues.*` values have priority when valid. If one is null or unavailable, the documented Great Circle and Rhumbline paths remain calculation fallbacks. In contrast, a canonical null target is an authoritative clear. The one synchronization `0x82` described above is never periodically refreshed, avoiding repeated audible waypoint behavior.

### Waypoint name visible but BTW/XTE missing

Check `navigation.course.nextPoint`, its `.position`, `navigation.position`, and (for meaningful XTE) `navigation.course.previousPoint.position`. The read-only monitor reports the selected source (`calcValues`, `legacy-course`, or `local-fallback`) and a suppression reason such as `missing-next-point-position`, `missing-vessel-position`, stale/skewed data, invalid coordinates, or a SeaTalk field-range limit. On the output side, a coherent target change must appear as `$STALK,85,...` followed by `$STALK,82,...`.

## Display Units

Display-unit synchronization uses SeaTalk command `0x24`.

Example:

```json
{
  "instrumentUnits": {
    "enabled": true,
    "source": "signalKPreferences",
    "speedAndDistance": "nautical",
    "sendOnStartup": true,
    "resendOnChange": true,
    "pollIntervalMs": 5000,
    "periodicRefreshSeconds": 0
  }
}
```

With `source` set to `signalKPreferences`, the plugin checks Signal K unit preferences and falls back to `displayUnits` metadata for representative speed and log paths. In this mode `speedAndDistance` is ignored: the Signal K admin UI stores its `nautical` default even when preferences are selected, so it must not override the resolved preference. `pollIntervalMs` is likewise used only by this source.

With `source` set to `configuration`, `speedAndDistance` is required and is the only input. A fixed setting cannot change while the plugin runs, so `resendOnChange` and `pollIntervalMs` have no effect; only `sendOnStartup` and `periodicRefreshSeconds` schedule output.

Supported coherent combinations:

| Signal K display preference | SeaTalk system |
| --- | --- |
| knots and nautical miles | `nautical` |
| mph and statute miles | `statute` |
| km/h and kilometres | `metric` |

SeaTalk `0x24` represents speed and distance as a single unit system. If Signal K specifies a mixed combination, such as knots with kilometres, the plugin logs the conflict and suppresses the command.

`resendOnChange: false` prevents preference changes from being sent, including indirectly through periodic refresh: once a system has been sent, a due refresh repeats that same system rather than a newly resolved one. If nothing has been sent yet (`sendOnStartup: false`), the first refresh sends the currently resolved system. The timer runs at the shorter of `pollIntervalMs` (only when change detection applies) and `periodicRefreshSeconds`, never faster than once per second; with change detection and refresh both disabled no timer is started. Changing any of these settings restarts the plugin and resets the last-sent state.

Measurement outputs are individually opt-in. Depth (`0x00`), water speed
(`0x20`/`0x26`), trip and total logs (`0x21`/`0x22`/`0x25`), and water
temperature (`0x23`/`0x27`) consume Signal K SI values and convert them at the
SeaTalk boundary. Do not enable two representations of the same measurement
unless the receiving instruments require both. Most importantly, do not enable
one when its Signal K source was decoded from the same SeaTalk bus: that would
create a feedback loop or compete with the installed talker.

The encoders do not invent unavailable status. Depth alarm, transducer-failure,
and display-unit flags are clear; high-resolution water speed marks only the
current sensor-1 speed valid and leaves average/secondary speed unavailable.
The ST50 `0x23` temperature form cannot represent negative Celsius values, so
use `0x27` for cold-water inputs.

## Display Lighting

Display-light synchronization uses SeaTalk command `0x30` and supports levels `L0` through `L3`.

The default source path is:

```text
electrical.switches.seatalkDisplayLights.dimmingLevel
```

The path may carry a ratio (`0..1`), percentage (`0..100`), or direct SeaTalk level (`0..3`). Use `valueFormat` when values could be ambiguous. A fixed configured level is also supported.

The plugin sends only on startup and genuine level changes, suppresses duplicate commands, and applies the configured minimum interval. During that interval it retains only the latest requested level. If the input returns to the already-sent level, or a newer value is emitted immediately after the interval, any obsolete trailing update is cancelled.

## Calibration Advisor

The calibration advisor is read-only. It compares `navigation.speedThroughWater` with `navigation.speedOverGround` over a rolling sample window and suggests an ST60 Speed/Tridata calibration factor.

### Wind calibration advice

Wind calibration is deliberately procedural rather than an automatic factor
derived from true wind. Calculated true wind uses the same apparent-wind sensor,
so it is not an independent reference and cannot validate that sensor.

For angle alignment, secure the vessel head-to-wind in open air, let the vane
settle, and compare port and starboard observations. Adjust the instrument's
wind-angle offset only after repeated symmetric readings; mast twist, heel,
upwash, sails, and nearby structures can bias a single observation.

For wind speed, compare steady apparent-wind readings with a calibrated,
independently positioned anemometer over several speeds. Apply a factor only
when the ratio is repeatable. Do not calibrate speed from a weather station,
forecast, or calculated true wind, and repeat checks after changes to cups,
bearings, mast wiring, or instrument supply voltage.

The displayed multiplier is:

```text
reference speed / measured speed
```

The suggested instrument value is:

```text
current ST60 factor * multiplier
```

The advisor rejects very low-speed observations, obvious ratio outliers, and marks a suggestion ready only after the configured minimum sample count and stability threshold are satisfied.

`minimumSamples` must not exceed `windowSize`, and `headingMinimumSamples` must not exceed `headingWindowSize`. Configurations that could never accumulate enough samples are rejected at startup.

GPS speed over ground is not normally equal to speed through water when current or tide is present. Use the advisor only in appropriate conditions, such as slack water, or validate with reciprocal measured-distance runs.

The heading advisor compares `navigation.headingMagnetic` with `navigation.courseOverGroundTrue` corrected by `navigation.magneticVariation`. It uses circular statistics so observations around 359°/0° remain coherent, and suggests a signed alignment offset to add to the currently configured instrument offset. Samples below the configured GPS speed are rejected. Validate the result on multiple steady reciprocal headings because current, leeway, sideslip, and local compass deviation can make course over ground differ from heading.

## Removed Legacy Configuration

Current releases reject unknown root properties, obsolete managed-feature fields, invalid types, unsupported enumerations, out-of-range values, and impossible calibration sample/window combinations at startup. This is intentional: invalid saved configuration should be fixed explicitly rather than silently ignored.

`navigationToWaypoint.sendInvalidOnClear` is retained only as an explicit migration field and must be `false`. Earlier releases defaulted it on, but the resulting partial `0x85` frame is not a valid passive clear operation and can make SeaTalk instruments report data errors.
