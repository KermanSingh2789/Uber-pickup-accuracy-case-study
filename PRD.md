# Product Requirements Document — Accurate Pickup Points & Location Integrity

**Product:** Uber
**Author:** Kerman Singh
**Date:** June 2026

## 1. Problem
Uber's pickup pin frequently doesn't match where the rider actually is. In dense urban areas GPS drifts, so the pin lands on the wrong side of the road, the wrong building entrance, or an unreachable point. Separately, location data can be spoofed using mock-location apps, which undermines trust in where a rider or driver truly is. The result: drivers go to the wrong spot, riders end up walking or getting cancelled on, ETAs are wrong, and both sides get frustrated.

## 2. Who has this problem
Riders requesting pickups in GPS-noisy environments — city centers, large campuses, malls, apartment complexes, and airports — and the drivers matched to them. It's most acute for first-time riders in an unfamiliar area and during peak hours when cancellations cascade.

## 3. Goal
A rider can confirm an accurate, reachable pickup point in a few seconds, and both rider and driver can trust that the displayed location is real — reducing wrong-spot pickups and "can't find rider" cancellations.

## 4. Proposed solution
A lightweight **"Confirm pickup point"** step after the rider sets a destination:
- The app shows the detected pin plus 2–3 nearby suggested pickup points (verified entrances, named gates, known landmarks) the rider can tap.
- A clear "Move pin" interaction with a visual of the street/building so the rider can correct drift.
- If the location signal is low-confidence (large GPS uncertainty radius) or flagged as mocked, the app nudges the rider to confirm or choose a suggested point before a driver is matched.
- The confirmed point is sent to the driver with a short human-readable label (e.g. "Gate 2, North side") instead of raw coordinates.

## 5. Requirements
- Must surface a pickup-confidence signal (high / low) derived from the GPS accuracy radius.
- Must offer nearby named pickup suggestions where map data supports it.
- Must let the rider adjust the pin with clear visual feedback.
- Must detect mock-location signals and route those requests through an extra confirmation step.
- Should pass a readable pickup label to the driver, not just coordinates.
- Should tolerate spotty connections by caching the last known good pickup points.

## 6. How we'd measure success
- Reduction in pickup-related cancellations (driver "can't find rider").
- Reduction in average pin-adjustment distance after the trip starts.
- Decrease in support tickets tagged "wrong pickup location."
- Increase in on-time pickups (driver arrives at the confirmed point).

## 7. Tradeoffs & risks
- A confirmation step adds friction. Mitigate by only forcing it when confidence is low and keeping it to one tap otherwise.
- Pickup suggestions depend on POI/map data quality, which varies by city.
- Mock-location detection can produce false positives (users with legitimate privacy tools), so it needs a soft confirmation path, not a hard block.
- Building verified pickup points at scale is an operations and data cost, not just an app change.

## 8. Open questions
- What GPS accuracy radius should trigger the low-confidence path?
- How do we source and verify named pickup points across different markets?
- Should repeated mock-location abuse affect a rider's or driver's trust score, and who owns that policy?
