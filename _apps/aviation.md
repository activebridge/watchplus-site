---
name: Aviation
order: 45
cat: tools
kind: app
new: true
accent: "#f47d12"
accent2: "#ffc35c"
zepp: 176494
tagline: Airport weather on your wrist
title: The METAR, <em>at a glance.</em>
pitch: "Check an airport's latest METAR from NOAA on your watch: flight category, wind and gusts, visibility, ceiling and how old the report is."
pro: Pro $4.99 once
shots: 1
chips: ["✈️ <span>VFR</span>", "💨 12G20 kt"]
facts:
  - { v: "NOAA", k: "Latest METAR for any ICAO airport" }
  - { v: "Decoded", k: "Plus the raw report" }
  - { v: "Offline", k: "Cached reports, staleness marked" }
features_title: Before you go, on your wrist.
features:
  - { i: "🟢", t: "Flight category", d: "VFR, MVFR, IFR or LIFR with wind, visibility and ceiling.", w: 3 }
  - { i: "📜", t: "Decoded and raw", d: "Swipe for the details or the raw METAR.", w: 3 }
  - { i: "🕒", t: "Report age", d: "Stale and missing data clearly marked." }
  - { i: "⚠️", t: "Your limits (Pro)", d: "Ceiling, visibility and gust limits." }
  - { i: "🛫", t: "More airports (Pro)", d: "Recent reports and what changed between them." }
steps:
  - { t: "Pick an airport", d: "Enter an ICAO code in the app's Zepp settings." }
  - { t: "Open Aviation", d: "The latest report, decoded." }
  - { t: "Swipe", d: "Details, raw METAR and more." }
plans:
  - { name: "Free", price: "$0", items: ["One airport", "Summary, details and raw METAR", "Offline cache"] }
  - { name: "Pro", price: "$4.99", per: "once", pro: true, items: ["More airports", "Recent reports and changes", "Personal limits", "Altitude"] }
faq:
  - { q: "Can I plan a flight with it?", a: "No. It is supplementary information: use an official briefing for flight decisions." }
  - { q: "Does it need my phone?", a: "Fresh weather needs your phone and internet; cached reports stay on the watch." }
final: Clear skies.
---
