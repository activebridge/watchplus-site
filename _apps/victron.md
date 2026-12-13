---
name: Battery Monitor for Victron
order: 64
cat: tools
kind: app
os: garmin
new: true
accent: "#3fd46a"
accent2: "#2e8bff"
garmin: 6e366209-bced-4b54-b264-02c78efa956c
tagline: Your Victron battery, solar and charger on your wrist
title: Your boat's or van's power, <em>one glance away.</em>
pitch: Reads your Victron devices straight over Bluetooth, the same Instant Readout VictronConnect shows. No phone, no internet, no GX device, no VRM login.
pro: Pro $9.99 once
gshots: 4
gsize: [400, 513]
chips: ["🔋 <span>87%</span>", "☀️ 245 W"]
facts:
  - { v: "No internet", k: "Reads Bluetooth adverts directly" }
  - { v: "Read-only", k: "Never pairs or changes a setting" }
  - { v: "3 devices", k: "Side by side with Pro" }
features_title: Off grid, still in the know.
features:
  - { i: "🔋", t: "Battery", d: "State of charge as a ring, volts, amps and time left (SmartShunt, BMV).", w: 3 }
  - { i: "☀️", t: "Solar", d: "Panel watts, charger stage, volts, amps and today's yield (SmartSolar, BlueSolar MPPT).", w: 3 }
  - { i: "🔌", t: "DC-DC", d: "Output and input volts and the charger stage (Orion Smart)." }
  - { i: "🌡️", t: "Smart Battery Sense", d: "Battery volts and temperature." }
steps:
  - { t: "Turn on Instant Readout", d: "In VictronConnect: Product info, Instant readout via Bluetooth. Copy the encryption key." }
  - { t: "Paste the key", d: "In Garmin Connect, this app's settings, Device 1 key." }
  - { t: "Open it", d: "Near your device." }
plans:
  - { name: "Free", price: "$0", items: ["One device"] }
  - { name: "Pro", price: "$9.99", per: "once", pro: true, items: ["Up to three devices", "Solar watts on the battery page", "Readings in the glance"] }
faq:
  - { q: "Is this a Victron app?", a: "No. It is not affiliated with or endorsed by Victron Energy B.V. Victron is a trademark of its owner." }
  - { q: "Does it update in the background?", a: "It reads while open; the glance shows the last reading it saved." }
final: Check the bank.
---
