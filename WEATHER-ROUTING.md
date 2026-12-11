# SailWatchPro

<p align="center">
  <a href="https://sailwatchpro.com/">
    <img alt="SailWatchPro" title="SailWatchPro" src="images/icon-76x76@2x.png">
  </a>
</p>

<p align="center">
  <strong>Weather Routing Guide</strong>
</p>

---

Route the whole course before the start, on every forecast model. See where the models agree and where they split, how sure each route is, and which sails to bring. Then save the route you mean to sail as the boat's plan.

Routing is on the web, at [sailwatchpro.com](https://sailwatchpro.com), under your boat's **Marks & courses**. On the water, the iPad routes from where the boat is to the next mark; see the [User Manual](USER-MANUAL.md#navigator).

**Not for navigation.** A route is a forecast, worked through a polar. It is a tactical aid, not a replacement for the boat's plotter or the navigator's judgement.

---

## Table of Contents

- [Who Can Route](#who-can-route)
- [Routing a Course](#routing-a-course)
- [Reading a Route](#reading-a-route)
- [Every Model as a Set](#every-model-as-a-set)
- [Comparing Routes](#comparing-routes)
- [How Sure Is It?](#how-sure-is-it)
- [Room to Play the Shifts](#room-to-play-the-shifts)
- [Correcting the Forecast](#correcting-the-forecast)
- [Saved Routes and the Plan](#saved-routes-and-the-plan)
- [Rounding Sides with Expedition](#rounding-sides-with-expedition)
- [After the Race: Did the Forecast Happen?](#after-the-race-did-the-forecast-happen)
- [Racing Rules](#racing-rules)
- [Coming to the iPad](#coming-to-the-ipad)

---

## Who Can Route

Anyone who may edit the boat's courses: the owner, the boat's managers, and anyone the owner or a manager adds under **Navigators** on the boat's **Crew** page. Saved routes belong to the boat, so the navigator's options are there on whichever computer they sign in from.

---

## Routing a Course

Open **Marks & courses**, expand a course, and choose **Route this course** above its map. The route runs in the browser, from:

- **Wind model.** HRRR inside the US, and ICON, GFS and ECMWF everywhere. **Finest covering** picks the most detailed model that covers the whole course.
- **Start.** When the gun goes. The forecast reaches 48–72 hours ahead, enough for a race of a day and a half or more.
- **Polar % day** and **Polar % night.** How much of the polar the boat sails, by day and after sunset.
- **The polar's wind height.** Forecasts give the wind at 10 m, and so do most polars: ORC and ORR certificates and designers' VPP figures. Such a polar gets the forecast as it is. A polar built from the boat's own masthead instruments is at masthead height, and the forecast is scaled up to the boat's mast height for it (about 8% at 20 m). Set which on the boat's polar page, **Wind at 10 m** (the default) or **Wind at the masthead**. The caption says which was used: "HRRR wind at 10 m, as the polar". Expedition users will know this as *Scale 10m wind*: 100% for a 10 m polar.
- **Margin under keel (m).** The route stays out of water too shallow for the boat's draft plus this margin, wherever the course has a depth grid. **Show shallow water** draws what that rules out.
- **The current**, where the course has it: Current Lab where it covers; otherwise NOAA's tidal current predictions at the nearest station within 1.5 nm, for places like The Race, Plum Gut and Hell Gate; otherwise the public current model. The caption lists which were used.
- **The course itself.** Every mark is rounded on its correct side.

**When the forecast ends before the finish.** HRRR's runs often stop at 18 hours, short of a distance race. The route then carries on in the next model whose forecast reaches further, in the order HRRR, GFS, ECMWF, ICON, and the caption says when: "HRRR to Sun 18:00, then GFS". A correction you typed applies only to the model you typed it for.

**Hold the last forecast hour.** If the race outlasts every forecast, the last hour's wind is held to the finish. Without it, a route that runs past the forecast stops there and says which model ended, and when.

---

## Reading a Route

The route is drawn on the map with its legs. Under it, a caption says the ETA, the elapsed time, what the route was worked from, and what to sail first. The **route table** lists the route step by step: time, mark, sail, true wind, boat speed, heading (true and magnetic), distance and apparent wind. It downloads as CSV.

**Dotted stretches** are beats and runs where the forecast doesn't place the tacks or gybes: sail the shifts. The fastest track is drawn faint underneath, and each dotted stretch says how its time splits between port and starboard **in the forecast wind**, for example "about 60% on port". On the water the shifts decide the real split.

---

## Every Model as a Set

**Route every model**, beside Route, runs the same start, polar % and margin through every wind model that covers the course, one after another. Each route is saved, grouped as one set in the saved list, and ticked for comparison, so the models can be laid side by side in one step.

---

## Comparing Routes

Tick up to four saved routes. Each draws on the map in its own colour and dash, and joins a table:

- **ETA** (the earliest in bold), elapsed time, each leg, distance, tacks and gybes.
- **Sails**: what each route calls for, longest first. Under the table, **Sails across them**: every sail any route needs for half an hour or more, and the sails only some routes need, with which. Use it to decide what to bring.
- **Where they part, and why**: when and where each route leaves the first, how far apart they get, and the wind each route had while they separated. For example: "While they part, Sat 14:40 to Sat 22:10: HRRR averages 18 kn from 250°, GFS 15 kn from 232°."

---

## How Sure Is It?

**Check the route against forecast error** routes the course again with the wind backed and veered 10°, 10% lighter and 10% stronger, and with the current 20% stronger and 20% weaker. The extra routes are drawn around the main one: the wind runs dashed in grey, the current runs in teal. Where they stay together, the route doesn't depend on the forecast being exactly right. Where they spread, that is the thing to watch. Up to six more routes, so it takes longer.

---

## Room to Play the Shifts

**Show where I can stray** shades the water you can sail through and lose less than ten minutes, in this forecast. It is a second search, back from the finish, so it takes longer. Inside the shading there is room to play the shifts and the fleet; outside it, the forecast says it costs.

---

## Correcting the Forecast

When you know how the forecast is off, from your own model scoring, the buoys or the brief, **Correct the forecast** applies it before routing:

| Field | What it does |
|-------|--------------|
| **Shift (min)** | Positive uses earlier forecast hours: the weather is behind the forecast. Negative: it is ahead of it. |
| **Scale (%)** | Wind speed as this percentage of the forecast. 100 is no change. |
| **Rotate (°)** | Positive veers the wind (clockwise), negative backs it. |
| **Fade over (min)** | Scale and rotation fade back to the forecast over this long from the start. 0 holds them all race. The shift is not faded. |

The route's caption says the correction it used, for example "wind corrected: 30 min earlier forecast, 110% speed, veered 5°, fading over 2 h". Navigators who use Expedition Marine will know these as its advanced wind options; hover over a field for the Expedition name.

---

## Saved Routes and the Plan

**Save route** after a run keeps the route with everything that made it: model and model run, start, polar %, margin, the options chosen, and when the forecast was fetched. The **Saved routes** list for the course shows each one's ETA, model and forecast age.

- **Show** draws a saved route in full, on the map and in the panel, without running it again.
- **Use these inputs** sets the model, start, margin and polar % from a saved route, to run it again on today's forecast.
- **Rename** and **Delete**.
- **Make plan** marks the route the boat means to sail, one per course. **Unmark plan** clears it.

A saved route is a snapshot: it says when its forecast was fetched, and a newer model run doesn't change it.

---

## Rounding Sides with Expedition

The router rounds each mark on the side the course gives it, so the course needs its sides: leave to port, leave to starboard, or gate. On a boat that runs Expedition Marine, keep one course, in Expedition, with the proper roundings:

- **Set the sides in Expedition's course,** or set them here and export the course to Expedition from **Marks & courses**. Importing Expedition's marks file brings Expedition's sides to the web, and never turns a side set here back into sail to mark.
- **Expedition's warning is expected.** Its isochronal optimiser doesn't use sides: when you optimise it shows "Warning - The isochronal algorithm cannot leave marks to port or starboard" and routes to each mark as if it were sail to mark. Leave the sides set; SailWatchPro needs them.
- **Where the two routes differ.** Near a mark left on one side, Expedition's route goes to the mark and SailWatchPro's goes round it, or straight past it when the mark lies off the line. That's expected: SailWatchPro's follows the sailing instructions.
- **Check the map.** A mark with a side shows its rounding line on the route map. With no sides set (every mark sail to mark), the router sails to each mark, as Expedition's does.

---

## After the Race: Did the Forecast Happen?

On the race's page, **Expected changes** holds the changes the weather brief told you to look for: a shift, a building breeze, a front. Use **Add an expected change**, or **Draft from a brief** and check the draft. After the race each is scored against the wind logged aboard: on time, early, late, or never came. Over a season that says which way the forecasts lean, which is what **Correct the forecast** is for next time.

---

## Racing Rules

Under RRS 41, a boat may not receive outside help during a race. Routing on the web is pre-race planning: do it before the start. During a race, routing happens aboard, on the iPad, from freely available forecasts, the buoys and the boat's own instruments. Nothing worked out ashore after the start is sent to the boat.

---

## Coming to the iPad

These are being built and are not in the App Store release yet:

- **The plan on the iPad chart.** The route marked as the plan reaches the boat's iPads, drawn under the iPad's own route. Only a plan saved before the gun shows during the race.
- **The whole course, aboard.** The iPad routes from where the boat is, through the marks not yet rounded, to the finish, and keeps routing as the race goes on, with the forecast corrected from the boat's own instruments.

---

## Support

- **Questions and help:** support@sailwatchpro.com
- **Bugs and feature requests:** [GitHub Issues](https://github.com/jbistis/SailWatchPro-Public/issues)
