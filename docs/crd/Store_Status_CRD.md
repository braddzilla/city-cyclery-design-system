---
id: store-status
name: Store status
version: 0.1.0
format: 2
lifecycle: requested
tier: feature
composition: basic
category: feedback
status:
  requirements: complete
  design_specs: not_started
  implementation: not_started
  docs_guidance: in_progress
figma:
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-17
---

# CRD: Store status

---

# 1 · Requirements

## Purpose

Helps people decide whether to visit the bike shop now, by showing at a glance whether it's open.
It also links to the store hours, for people planning a later visit.

## Scope

**In scope:**

* The shop's current status, with the time that matters most for that status
* A link to the store hours

**Out of scope:**

* The full weekly hours: use the Store hours table
* Holiday or closure news, such as the reason for a closure: use a Banner
* Workshop or service status, such as repair waiting times: needs its own component
* Online order status: needs its own component

## Anatomy

* **Container**: the pill that holds every other part
* **Signal light**: a circle with a bike inside, coloured by status
* **Label**: the status, followed by its time where there is one
* **Arrow**: the trailing icon that shows the container is a link

## Functional requirements

* F1: The container is a single link that holds every other part.
* F2: The consumer supplies the link's destination.
* F3: The status is worked out in the shop's local time, never the visitor's.
* F4: On a date with special hours, those hours replace the regular weekly hours.
* F5: The container has its own solid background.
* F6: The arrow shows in every state.
* F7: Each day has at most one opening time and one closing time.

## States

* S1: Open: from opening time until Closing soon begins. The signal light is green.
* S2: Closing soon: the last 45 minutes before closing time. The signal light is amber.
* S3: Closed: from closing time until the next opening time. The signal light is neutral grey.
* S4: Unknown: today's hours are missing or can't be loaded. The signal light is neutral grey.
* S5: Hover: the container changes appearance, in every status.
* S6: Pressed: the container changes appearance, distinct from hover, in every status.

## Behaviour

* B1: The status updates without a page reload when the shop's state changes.
* B2: When the label doesn't fit on one line, it wraps and is never truncated.
* B3: The status changes without animation.

## Content

* C1: Open reads "Open · {opening time} to {closing time}", e.g. "Open · 10am to 5pm".
* C2: Closing soon reads "Closing soon · {closing time}", e.g. "Closing soon · 5pm".
* C3: Closed reads "Closed · Opens {day} {opening time}", e.g. "Closed · Opens Mon 10am".
* C4: Unknown reads "See store hours".
* C5: Closed leaves out the day when the shop next opens later the same day, e.g. "Closed · Opens 10am".
* C6: Times show minutes only when they aren't on the hour, e.g. "10am", "5:30pm".
* C7: When the next opening is seven or more days away, Closed shows its date in place of the day and time, e.g. "Closed · Opens Jan 5".

## Accessibility

* A1: In Open, Closing soon and Closed, the link's accessible name is the label followed by "see store hours".
* A2: In Unknown, the accessible name is the label alone.
* A3: The signal light and arrow are hidden from assistive technology.
* A4: A status change is not announced, so the component has no live region.

## Integration

**Composition rules:**

* I1: The component and the Store hours table read the same source of regular and special hours.

**Children:** none

**Used in:** the home page hero

## Ruled out

* A countdown to closing: it needs constant updating, and goes wrong when a page is cached or a device sleeps
* An Opening soon status: Closed already shows the next opening time
* A red signal light for Closed: being closed overnight is normal, and red means error in this system
* A different icon for each status: the signal light's colour and the label already show the status
* Showing Closed when the hours are unknown: it could turn customers away while the shop is open
* A second size or style: the hero is the only place it's used
* Hours split across a day, such as closing for lunch: the shop doesn't keep them
* A stock bike icon: the bike should have the shop's own character

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

* The shop keeps the hours up to date itself, and sets special hours well in advance for the whole year.
* The icon set has no bike, so the designer is drawing one.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-17: Closing soon starts 45 minutes before closing (S2): enough time to ride over and still get something done.
* 2026-12-17: The arrow always shows (F6): status labels usually aren't clickable, and touch screens have no hover to reveal a link.
* 2026-12-17: The signal light is a bike in a circle, coloured by status (S1–S4): it reads like a traffic light.
* 2026-12-17: The container has its own background (F5): the hero image can change without making the label hard to read.
* 2026-12-17: Status changes aren't announced (A4): they would interrupt people reading something else.
* 2026-12-17: Pressed has its own look (S6): touch screens have no hover, so it's the only sign a tap registered.
* 2026-12-17: The status changes without animation (B3): updates are meant to be quiet, and few people will see one.
* 2026-12-17: Open uses "to" between its times, not a dash (C1): some screen readers skip a dash, and the spoken text then matches the screen.
* 2026-12-17: A closure of a week or more shows a date (C7): a day name alone would be taken for this week.
* 2026-12-17: One source of hours (I1): the status and the table can never disagree.
* 2026-12-17: The label wraps (B2): truncating would cut off the time, which is what people came for.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* In the home page hero, to help people decide whether to visit now

**When not to use:**

* To explain why the shop is closed: use a Banner alongside it
* As a general status label: it only works for opening hours

**Patterns:**

**Content:**

## Gotchas

* If special hours aren't kept up to date, it can say "Open" when the door is locked (F4).

---
