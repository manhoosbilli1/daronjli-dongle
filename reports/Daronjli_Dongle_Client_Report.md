# Daronjli Dongle — Design Review for the Client

**Prepared:** 2026-05-14
**About this document:** a plain-language walk‑through of the current electronics design
for the necklace‑worn device — what is inside it, what each part does for *your* product,
how well it currently meets your goals, and what to expect on the road to a finished,
sellable device. No engineering jargon required.

---

## 1. What the device is

The Daronjli Dongle is a small, battery‑powered, wirelessly‑connected wearable designed
to hang on a necklace. It charges over a standard USB‑C cable. Inside, it has a wireless
"brain" (Wi‑Fi and Bluetooth), a motion sensor so it knows when it is being moved or
worn, a small vibration motor for gentle alerts you can feel, status lights, and a
rechargeable battery with its own charging and "fuel‑gauge" electronics so it can report
how much charge is left.

In short: it is a self‑contained, rechargeable, connected pendant. The component choices
behind it are, on the whole, sensible and modern — this is a credible design.

---

## 2. What's inside, and why each piece is there

Think of the device as six cooperating sub‑systems:

**1. Power‑in and charging.**
A USB‑C socket brings in power. A dedicated charging chip looks after the rechargeable
battery — it tops the battery up safely, watches its temperature, and (importantly) lets
the device run *and* charge at the same time without the two interfering. This is the
right kind of chip for a wearable: it removes a whole category of "does it run on USB or
on battery?" headaches by handling the hand‑off automatically.

**2. The brain (wireless module).**
A single, well‑known wireless module does the thinking and the Wi‑Fi/Bluetooth
communication. Crucially, this module is **already certified** by its manufacturer for
its radio. That is a real head start — it means a large part of the wireless‑compliance
work is leveraged rather than done from scratch (more on that in Section 5).

**3. Motion sensing.**
A tiny accelerometer tells the device when it is moving, tapped, or at rest. For a
necklace product this is what lets it know it is being worn, wake on movement, count
activity, and so on — and it is a low‑power part, which suits a wearable.

**4. Haptic feedback (the "buzz").**
A small motor driven by a dedicated haptic chip gives the wearer a gentle, controllable
vibration — useful for silent notifications. The haptic chip can be switched fully off by
the brain when not in use, which is good for battery life.

**5. Status lights.**
A few small indicator lights show charging status, and a single colour ("RGB") light can
be used for richer visual feedback to the wearer.

**6. The debug / programming port.**
Extra electronics let a developer connect over the USB‑C cable to load and update the
device's software. This is a development and factory convenience; the end user never
interacts with it directly.

A "battery fuel gauge" chip sits alongside all of this and reports the remaining battery
percentage, just like a phone.

---

## 3. How well it meets your goals — honest scorecard

You set five goals: **low‑profile, low‑power, safe, CE/EMC‑ready, and ready to build as a
test prototype.** Here is a frank assessment.

| Goal | Status | Comment |
|------|--------|---------|
| **Low‑profile** | ◑ On track, with limits | The board is small and uses surface‑mount parts throughout. But two things set a hard floor on size and thickness: the wireless module and the USB‑C socket. You can't make it arbitrarily thin while keeping both. |
| **Low‑power** | ◑ Achievable, not yet achieved | The core power design is capable of being very efficient. However, *standby* battery life — how long it lasts sitting unused — is currently limited by a couple of design choices that keep drawing power even when the device is "asleep." These are fixable, and fixing them is the single biggest lever on battery life. |
| **Safe** | ◑ Reasonable foundation, needs the formal work | The right protective and battery‑management parts are present. But "safe" as a *claim* depends on completing battery safety, electrical safety, and the associated testing — that work has not been done yet (Section 5). |
| **CE / EMC‑ready** | ○ Not yet — see Section 5 | "CE‑ready" is not a switch you flip. It is a set of tests and assessments. The design is *compatible* with getting there, and the certified wireless module helps, but the testing itself still lies ahead. |
| **Prototype‑ready** | ○ One more engineering pass needed | A detailed engineering review has been completed and it found a set of corrections that need to be made before the first prototype is built. This is completely normal at this stage of a design — the corrections are understood and in hand. It does mean "build it today" is premature; "build it after this revision" is realistic. |

**Bottom line of the scorecard:** the *concept and the parts list are sound*. What stands
between here and a good prototype is a normal round of engineering clean‑up, plus
finishing the manufacturing parts list. What stands between a prototype and a *sellable*
product is testing and certification — and that is a bigger, longer step than it sounds
(Section 5).

---

## 4. Assumptions worth revisiting

These are not criticisms of the engineering — they are common, reasonable assumptions
that product owners make, and that it helps to correct early so plans and budgets are
realistic.

**"The schematic is basically done, so we're close to manufacturing."**
A schematic is the *circuit idea*. Between it and a manufacturable product still sit: an
engineering correction pass, the physical board layout, sourcing every single part, a
prototype build, testing, and certification. The schematic being mature is good progress
— but it is one milestone of several, not the finish line.

**"A working prototype means we have a product."**
A prototype proves the idea works. A product additionally has to be reliably
manufacturable, safe, certified, and consistent unit‑to‑unit. Expect at least one or two
iterations between "first prototype that powers on" and "design we can sell."

**"CE compliance is a checkbox / one test."**
It is not. For a battery‑powered, wirelessly‑connected, body‑worn device it is a *suite*
of separate tests and assessments (Section 5). It takes time and budget, and it should be
planned for now, not discovered later.

**"Low power just happens because the parts are efficient."**
Efficient parts help, but low power — especially long *standby* life — is a discipline.
There is a genuine tension between features that are "always on" (lights, the radio
listening for connections) and battery life. Decisions about what stays awake, and for
how long, directly set how often the wearer has to recharge.

**"Low‑profile means we can make it as thin/small as we like."**
The wireless module and the USB‑C connector are the two biggest, tallest items, and they
don't shrink. The realistic minimum size and thickness of the product is largely set by
those two. If "thin" is a hard product requirement, that conversation should happen now.

**"The battery is just a battery."**
A rechargeable lithium battery in a worn product carries real weight in safety and
paperwork: how it is protected, how it is certified, and even how it is legally shipped.
It is one of the more regulated parts of the whole product.

---

## 5. What "CE compliant" actually involves

To legally sell this device in the EU with a CE mark, it has to pass a *set* of tests and
assessments — not one. Because it is battery‑powered, charges over USB, contains a 2.4 GHz
radio, and is worn against the body, the core list is:

**Core CE testing (under the Radio Equipment Directive):**
1. **Radio performance** — that the Wi‑Fi/Bluetooth transmitter behaves correctly and
   stays within its allowed band (standard EN 300 328).
2. **Electromagnetic compatibility — emissions** — that the device doesn't interfere with
   other electronics (standard EN 301 489‑1).
3. **Electromagnetic compatibility — radio data** — the same, specific to data radios
   (standard EN 301 489‑17).
4. **Electrical safety** — that the device is safe to handle and use (standard
   EN IEC 62368‑1).
5. **RF exposure** — because it is worn on the body, that its radio emissions are within
   safe human‑exposure limits (standard EN IEC 62311).

**Additional compliance obligations that go alongside the CE mark:**
6. **RoHS** — restricted hazardous substances in the electronics.
7. **REACH** — chemical‑substance declarations.
8. **WEEE** — e‑waste marking and registration.
9. **EU Battery Regulation** — battery marking and design rules.
10. **UN 38.3** — a battery transport‑safety test that is required just to legally *ship*
    the product.

So realistically you are looking at **about 5 core test campaigns plus roughly 5 further
compliance items — on the order of 10 distinct things** to close out.

**The good news:** the wireless module was chosen pre‑certified. If the final design
respects the module maker's integration rules, items 1–3 can largely lean on the module's
existing certification rather than being done from scratch — a meaningful saving in time
and money. It is not automatic (the finished product still needs its own testing), but it
is a real advantage of the chosen approach.

**The planning point:** budget time and money for a *pre‑compliance* check before any
formal CE testing — it is far cheaper to find and fix an issue on the bench than at a
certification lab.

---

## 6. Ways to make it better

- **Battery life:** the biggest, cheapest win available. A small change to how the
  "always‑on" parts are powered would take the device from lasting roughly a couple of
  weeks on standby to lasting *months*. Strongly worth doing for a wear‑and‑forget
  product.
- **Simplicity:** there is an opportunity to remove some of the development/debug
  electronics in the production version, which would save board space and cost — helpful
  for a low‑profile product.
- **Cost at volume:** the current design is built almost entirely from common,
  inexpensive, widely‑stocked parts, which is good. A few parts are either expensive or
  in short supply and have lower‑cost, better‑stocked alternatives — worth swapping in
  before committing to a production order.
- **Sourcing readiness:** the manufacturing parts list still needs to be fully completed
  (every part pinned to a specific, in‑stock, orderable item). This is routine but it has
  to be finished before anyone can build or quote the board.
- **Robustness for a worn device:** as the design firms up, it is worth deciding how the
  board is protected mechanically and from sweat/moisture — a necklace product lives a
  harder life than a device on a desk.

---

## 7. Bottom line & recommended next steps

**Overall:** this is a solid, sensible design built on good, modern, well‑chosen parts.
The architecture is right for a connected wearable. It is **not** a re‑think situation —
it is a "finish the job properly" situation.

**Where it really stands:**
- Concept and parts selection: **good.**
- Engineering detail: **one normal correction pass away from prototype‑ready.**
- Battery life: **capable of being excellent; a couple of choices currently hold it
  back.**
- Manufacturing readiness: **the parts list still needs completing.**
- Certification: **not started — and it is a bigger step than it sounds (Section 5).**

**Recommended next steps, in order:**
1. Apply the engineering corrections identified in the detailed review, then build the
   first prototype.
2. Make the battery‑life decisions now — they are cheap to do early and expensive to
   retrofit.
3. Finish the manufacturing parts list and swap the few problem parts for well‑stocked
   alternatives.
4. Plan and budget the certification path early (Section 5), including a pre‑compliance
   check before formal testing.
5. Decide the mechanical/enclosure and "low‑profile" targets explicitly, so the layout
   work is done against real numbers.

None of this is alarming — it is the normal shape of taking a hardware product from a
good design to a shippable one. The important thing is that the foundation is sound.
