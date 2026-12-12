# SailWatchPro Advisories

An advisory is SailWatchPro telling you something you would want to know, without being asked: a shift that is not going away, a layline coming up, a sail that no longer suits the breeze, water that is getting thin.

This page lists every advisory, what it means, when you can expect to see it, and what to do about it.

Advisories support the crew's judgment. They do not replace it, and they are not for navigation.

## How advisories work

**Priority.** Each advisory has one of three levels.

| Level | Color | Meaning |
|---|---|---|
| Info | Blue | Worth knowing. No action needed yet. |
| Warning | Orange | Something is costing you, or soon will. Decide what to do. |
| Critical | Red | Act now. |

**One at a time.** An advisory replaces its own earlier version, so you never see a stack of the same message. If the situation continues, the advisory stays and its numbers update.

**They clear themselves.** When the condition ends, the advisory goes away. You can also dismiss one yourself.

**On the Apple Watch.** Active advisories appear on the Watch, one card each, with a Dismiss button. Dismissing on the Watch dismisses it on the iPhone too.

**Settings.** In Settings → Advisories you can turn advisories on or off, filter by category and priority, and choose how many to keep.

## Which plan you need

| Plan | Advisories |
|---|---|
| Free | Safety advisories only |
| Instruments+ | All advisories |
| Expedition Connect | All advisories, including those that use Expedition's targets and sail recommendations |

A few advisories need a particular sensor or setup. Each entry below says what it needs.

---

## Safety

Available on every plan.

### Depth Data Critical
- **Level:** Critical
- **What it tells you:** The depth sounder is reading zero or less. Either the sensor has failed or the water is extremely shallow.
- **What to do:** Treat it as shallow until you know otherwise. Check your position.
- **Needs:** Depth sounder. Your draft entered in the boat's setup.

### Shallow Water Warning
- **Level:** Critical
- **What it tells you:** Depth is less than about 1.2 times your draft.
- **What to do:** Change course toward deeper water.
- **Needs:** Depth sounder and your draft.

### Depth Advisory
- **Level:** Warning
- **What it tells you:** Depth is less than about 1.5 times your draft.
- **What to do:** Watch the depth and be ready to change course.
- **Needs:** Depth sounder and your draft.

### Shoaler Than Charted
- **Level:** Critical
- **What it tells you:** For the last minute, the sounder has read less water than the chart and the tide predict for where you are.
- **What to do:** Check your position and the depth, and head for deeper water.
- **Needs:** Depth sounder, a position fix, and a depth reference (waterline, keel or transducer) set on the web. Not for navigation.

### Excessive Heel Angle
- **Level:** Warning
- **What it tells you:** The boat is heeling more than 35 degrees.
- **What to do:** Reduce sail, ease sheets or change course.
- **Needs:** Heel sensor.

### High Speed in Strong Conditions
- **Level:** Info
- **What it tells you:** You are going fast in a lot of wind.
- **What to do:** Keep an eye on it and consider reducing sail.
- **Needs:** Wind and boat speed.

### Forestay Load Over Maximum
- **Level:** Warning as you approach the rig's maximum, Critical when you reach it
- **What it tells you:** Forestay load is at or near the maximum you set for the rig.
- **What to do:** Ease the load.
- **Needs:** Forestay load sensor. Maximum forestay load entered in Settings.

---

## Tactical

Instruments+ or Expedition Connect. Raised while racing.

### Layline
- **Level:** Info on approach, Warning at the layline and when overstood
- **What it tells you:** How long until you reach the layline to the next mark, when you are on it, and by how much you have overstood.
- **Example:** "Tack to [mark] in ~4 min." Then: "At the layline to [mark]."
- **What to do:** Get the crew ready on approach. Tack or gybe when you reach it.
- **Needs:** An active mark.

### Mark Reachable
- **Level:** Info
- **What it tells you:** You are still sailing upwind angles, but you can now lay the windward mark by bearing off, at better speed.
- **What to do:** Bear off to a direct course to the mark.
- **Needs:** An active mark.

### Board to the Mark
- **Level:** Info, rising to Warning when the difference is large, lasting, or has cost real distance
- **What it tells you:** The other tack (or gybe) is pointing closer to the mark than the one you are on, and has been for a while. It can also tell you what staying on this board has cost.
- **Example:** "Port tack points 12° closer to [mark], 2 min, and growing."
- **What to do:** Consider tacking or gybing. The advisory says which.
- **Good to know:** It stays quiet just after a tack or gybe and while you are approaching a layline. In an oscillating breeze it stays at Info.
- **Needs:** An active mark. On by default. Settings → Advisories → Shifts.

### Wind Shift Approaching
- **Level:** Warning when nearby weather stations and the forecast agree, Info when only one of them shows it
- **What it tells you:** Stations around you are showing a steady shift that has not reached the boat yet.
- **Example:** "Stations are showing a veering shift that hasn't reached your position yet."
- **What to do:** Favor the side of the course the shift will reward. The advisory says which.
- **Needs:** Weather stations near your racing area. Forecast monitoring on.

### Sail Mismatch
- **Level:** Warning
- **What it tells you:** Expedition recommends a different sail from the one you are flying.
- **Example:** "Expedition recommends changing to the J2. You are currently flying the J1."
- **What to do:** Consider changing to match.
- **Needs:** Expedition Connect. The sail you are flying recorded in the app or in Expedition.

---

## Sail Selection

Instruments+ or Expedition Connect. Raised while racing.

### Sail Change Recommended
- **Level:** Warning
- **What it tells you:** By your crossover chart, the sail you are flying is no longer the best one for these conditions.
- **What to do:** Consider changing sails.
- **Needs:** A sail crossover chart loaded for the boat. The sail you are flying recorded in the app.

---

## Navigation

Instruments+ or Expedition Connect.

### Faster Route
- **Level:** Info
- **What it tells you:** The route has been worked out again with the latest weather, and there is a faster one than the route you are sailing. It says why it is faster, where the two routes part, the new arrival time, and whether the case is convincing or marginal.
- **What to do:** Look at it on the chart and accept or ignore it.
- **Needs:** Re-routing on. It is on by default for longer races, and the navigator can change it for each race. Not for navigation.

---

## Performance

Instruments+ or Expedition Connect. Most are raised while racing.

### Below Target Performance
- **Level:** Info
- **What it tells you:** Over the last several minutes the boat has been well under its polar speed.
- **What to do:** Check trim, sail choice and what is on the foils.
- **Needs:** Polars for the boat.

### VMG Below Target
- **Level:** Info
- **What it tells you:** Progress toward the wind (or away from it, downwind) has been well under target. Shows actual and target VMG.
- **What to do:** Check your angle and your speed against target.
- **Needs:** Polars for the boat.

### Target Angle
- **Level:** Info, Warning or Critical, by how far off you are
- **What it tells you:** You have been sailing consistently off the target wind angle: pinching or footing upwind, too high or too deep downwind.
- **What to do:** Bear off or come up to target. The advisory says which.
- **Good to know:** It stays quiet when the wind direction is very unsteady.
- **Needs:** A target wind angle, from your polars or from Expedition.

### Heel Off Target
- **Level:** Info or Warning
- **What it tells you:** Heel is above or below the target for these conditions.
- **What to do:** Depower if over, power up if under.
- **Needs:** Heel sensor. Target heel from Expedition, or from the boat's heel polar when the app works out the race numbers itself.

### Excessive Rudder Angle
- **Level:** Info or Warning
- **What it tells you:** Upwind, you have been carrying more rudder than the boat's target. At Warning level the rudder is acting as a brake.
- **What to do:** Ease sheets, flatten sails or depower to balance the boat.
- **Needs:** Rudder angle sensor. The target is the upwind rudder angle set for the boat on the website (Polar performance), brought in by Import Setup; with none set, a general allowance is used.

### Forestay Load Off Target
- **Level:** Info or Warning
- **What it tells you:** Upwind, forestay load is over or under the target for this wind speed.
- **What to do:** Ease the forestay if over, add tension if under.
- **Needs:** Forestay load sensor and a target table for the boat.

### Pushing Against Current or Leeway
- **Level:** Info, Warning or Critical, by how much speed you are losing
- **What it tells you:** Over the last several minutes you have been losing speed over the ground compared with speed through the water. It also says whether the other tack looks better or worse.
- **What to do:** Check the other tack.
- **Needs:** Boat speed and GPS.

### Wind Direction Calibration
- **Level:** Info or Warning
- **What it tells you:** True wind direction reads consistently different after each tack. That points to calibration, not to the wind.
- **What to do:** Check compass and wind instrument calibration.
- **Needs:** Several tacks in the same race.

### Apparent Wind Angle Calibration
- **Level:** Info or Warning
- **What it tells you:** Apparent wind angle reads consistently wider on one tack than the other.
- **What to do:** Check the masthead unit's alignment.
- **Needs:** Several tacks in the same race.

### Wind Speed Upwind and Downwind
- **Level:** Info or Warning
- **What it tells you:** True wind speed reads consistently different upwind and downwind.
- **What to do:** Review the wind speed correction for the boat.
- **Needs:** Several mark roundings in the same race.

---

## Weather

Instruments+ or Expedition Connect.

### Rapidly Falling Barometric Pressure
- **Level:** Warning
- **What it tells you:** Pressure is falling fast.
- **What to do:** Shorten sail and check the forecast.
- **Needs:** Barometer.

### Dangerous Pressure Drop
- **Level:** Critical
- **What it tells you:** Pressure is falling very fast.
- **What to do:** Seek shelter.
- **Needs:** Barometer.

### Rising Barometric Pressure
- **Level:** Info
- **What it tells you:** Pressure is rising quickly.
- **What to do:** Expect lighter wind and clearing skies.
- **Needs:** Barometer.

### Frontal Passage Likely
- **Level:** Warning
- **What it tells you:** Air temperature and pressure have both dropped sharply in a short time.
- **What to do:** Prepare to shorten sail.
- **Needs:** Barometer and air temperature sensor.

### Forecast Wind Direction Shifting
- **Level:** Info, Warning or Critical, by how much the forecast keeps changing
- **What it tells you:** Each new forecast is moving the wind direction further the same way. At Critical, the forecast direction should not be relied on.
- **What to do:** Watch the trend. At Critical, consider re-running your routing.
- **Needs:** Forecast monitoring on.

### Forecast Wind Speed Shifting
- **Level:** Info, Warning or Critical
- **What it tells you:** Each new forecast is making the wind stronger, or lighter, than the last.
- **What to do:** Watch the trend and review your sail plan.
- **Needs:** Forecast monitoring on.

### Expected Change Arrived
- **Level:** Info
- **What it tells you:** A change your race weather brief expected has shown up in the boat's own wind, and whether it came early, on time or late.
- **What to do:** If it is early or late, expect the rest of the brief to run early or late too.
- **Needs:** A weather brief loaded for the race.

### Expected Change Not Here
- **Level:** Info
- **What it tells you:** The brief expected a change by now and the boat's wind does not show it.
- **What to do:** Check whether your plan still depends on it.
- **Needs:** A weather brief loaded for the race.

### Dew on Deck
- **Level:** Info
- **What it tells you:** Near shore around sunset, the air is close to saturation. The evening breeze is likely to hold better offshore.
- **What to do:** Stay seaward for more wind.
- **Needs:** Expedition Connect and a humidity sensor.

### Dry Deck
- **Level:** Info
- **What it tells you:** Near shore around sunset, the air is dry. A land breeze is likely.
- **What to do:** Work toward shore to pick it up.
- **Needs:** Expedition Connect and a humidity sensor.

---

## Related cards

Three Navigator cards come with Instruments+ and Expedition Connect. They are not advisories and do not appear in the advisory list.

- **Tidal gate.** Which passage to take when a tidal gate is ahead, with your arrival time.
- **Mark a change.** A before-and-after comparison of performance around a change the crew marked.
- **Expected changes.** The changes in your race weather brief, scored live against the boat's wind.

---

Questions or a suggestion for a new advisory: use the Contact page at sailwatchpro.com.
