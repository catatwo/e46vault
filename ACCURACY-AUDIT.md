# E46 Vault Accuracy Audit — 2026-07-07

> **Status: FIXES APPLIED** (same day, 167 files changed). This document is retained as the record of what was found and corrected. The gearbox page was renamed `getrag-s6s-420g.mdx` → `zf-s5d-320z.mdx` (sidebar updated); `fuse-chart.json` was rebuilt from published E46 fuse assignments.

**Scope:** all 252 MDX content pages + 5 JSON data files, fact-checked against BMW TIS/Bentley-derived references, RealOEM/parts catalogs, and E46 community documentation. Eight parallel review passes; disputed items cross-verified with web sources.

**Verdict: the site is NOT reliable as-is.** The JSON data tables (torque specs, fluid capacities, fault codes, part numbers) are largely accurate, but the MDX prose contains 100+ distinct factual errors — many systematic. Roughly 90–100 of the 252 pages contain at least one confirmed error.

---

## Section verdicts

| Section | Verdict | Notes |
|---|---|---|
| `src/data/torque-specs.json` | GOOD | Verified against TIS/Bentley; 2 minor issues (diff plug 70→65 Nm; lug torque note OK but contested) |
| `src/data/fluid-capacities.json` | GOOD | Verified incl. transmission assignments; 2 fixes (diff 0.9→~1.1L; heater note) |
| `src/data/fault-codes.json` | GOOD | No errors found |
| `src/data/part-numbers.json` | MOSTLY GOOD | Water pump PN wrong; cabin filter "set of 2" wrong; heater-valve descriptor wrong |
| `src/data/fuse-chart.json` | BAD | Chart appears fabricated — real glovebox panel has 60+ positions, not 31; key assignments contradict published E46 charts |
| engine/ (40) | BAD | 28/40 files with issues; nearly every cooling-section part number wrong |
| transmission/ (22) | BAD | Gearbox misattributed site-wide; auto trans history inverted; all diff ratios wrong |
| brakes/ (8) | BAD | Rotor specs wrong, fictitious screw-in rear pistons, wrong ABS module, unworkable parking-brake procedure |
| suspension/ (15) | BAD | Fictitious "5-link" rear, wrong caster/camber-adjustability, wrong part numbers; torque values mostly correct |
| electrical/ (28) | BAD | Fabricated fuse chart, E38/E39 module architecture/locations, bogus battery registration |
| problems/ (21) | MIXED | Diagnosis prose good; 5 of 6 part numbers wrong; 4 substantive diagnostic errors |
| maintenance/ (16) | BAD | Wrong tool sizes, part numbers, plug gaps, filter counts; dangerous rear-piston instruction |
| body/ (25) | MIXED | 12/25 files with errors — features borrowed from other BMW generations |
| wheels/ (6) | MIXED | Hardware specs correct; OEM wheel style catalog substantially wrong |
| steering/ (6) | MOSTLY GOOD | Wrong rack ratio, phantom cotter pins, Allen-vs-Torx airbag screws |
| hvac/ (10) | MIXED | Two wrong part numbers, phantom second cabin filter |
| overview/ (9) | BAD | Launch/facelift/ZHP dates wrong, wrong gearbox, bad VIN prefixes, 6 bad paint codes |
| performance/ (13) | MIXED | NA-tuning framing good; wrong supercharger kit/output, M3 diff & caliper claims wrong |
| reference/ (17) | MIXED | Fault codes/fluids/TSBs clean; parts pages systematically wrong; wire-color convention swapped |
| buying/ (8) | GOOD | One minor color nit |
| resources/ (7) | MOSTLY GOOD | BimmerCode/BimmerLink don't support E46; two channel/forum descriptions wrong |

---

## Fix first: safety- and hardware-risk errors

1. **`maintenance/diy/brake-pads.mdx` + `brakes/rear.mdx`** — claim rear caliper pistons "screw in clockwise — do NOT push straight in." E46 rear pistons compress straight in (parking brake is a separate drum-in-hat). Using a wind-back tool as instructed can damage the caliper.
2. **`brakes/overview.mdx` + `brakes/rear.mdx`** — minimum rotor thickness wrong: front is 23.4mm (doc says 22.4), rear is 20.4mm (doc says 17.4). As written it would approve rotors 3mm past their wear limit. Rear rotor is 320×22mm new, not 320×20.
3. **`suspension/coilovers.mdx`** — "torque strut top nuts to 64 Nm." 64 Nm is the center piston-rod nut; the three M8 upper-mount-to-tower nuts are 24 Nm (34 Nm for 21mm-flange type). 64 Nm will strip or snap the studs.
4. **`brakes/parking-brake.mdx`** — adjustment procedure says to remove the rotor and then expand shoes "until slight drag" — impossible with the drum removed. Real procedure: rotor installed, adjust the star wheel through a wheel-bolt hole, lock then back off ~10 teeth.
5. **`vanos/diagnosis.mdx`** — solenoid resistance spec "~7–8Ω" would condemn healthy solenoids (M54 VANOS solenoids measure ~10–12Ω).
6. **`problems/abs-sensor.mdx`** — "test sensor resistance (~1,000Ω)": E46 wheel speed sensors are active Hall-effect; a resistance test is invalid and will mis-diagnose good sensors.
7. **Wheel lug torque (multiple pages + JSON)** — contested, not wrong: original E46 TIS/Bentley spec is 100±10 Nm; BMW's later service bulletin standardized 120 Nm (current dealer practice). State both, as `torque-specs.json` already does; `reference/torque-specs.mdx` gives 120 Nm with no caveat.

---

## Systemic error patterns

**1. Part numbers contaminated from other BMW models.** The MDX prose part numbers are wrong far more often than right; the curated `part-numbers.json` is mostly correct. Confirmed cross-model contamination:
- Expansion tank "17 13 7 543 003" = E65 7-series part (correct: 17 11 7 573 781) — in `problems/expansion-tank.mdx`, `cooling/expansion-tank.mdx`, `cooling-system-overhaul.mdx`, `reference/parts/cooling-parts.mdx`
- Valve cover "11 12 7 588 412" = N20 engine part — and is literally the formatting example from CLAUDE.md leaked into content (`problems/oil-leaks.mdx`, `reference/parts/engine-parts.mdx`). Correct M54 gasket set: 11 12 0 030 496.
- Oil pan gasket "11 13 7 548 031" = N52/E9x (correct: 11 13 1 437 237)
- Alternator "12 31 7 515 030" = MINI Cooper 105A part
- Blower motor "64 11 8 372 493" = E39 (correct: 64 11 6 933 910)
- A/C compressor "64 52 6 918 751" = E46 4-cylinder Calsonic (330i uses Denso 64 52 6 910 458 / 6 916 232)
- Spark plug "Bosch FR7LPP332W" = N52-era plug incl. wrong thread specs M12×1.25/26.5mm (M54: NGK BKR6EQUP / Bosch FGR7DQP+, M14×1.25, 19mm reach)
- Water pump "11 53 1 437 040" = thermostat assembly PN (correct pump: 11 51 7 527 910) — in JSON **and** three MDX pages
- Oil filter "11 41 7 837 131" = nonexistent (correct: 11 42 7 512 300; the JSON has it right)
- Air filter "13 72 1 730 946" = M52TU/M56 E46 filter (M54 330i: 13 72 1 744 869 = Mann C 25 114/1)
- Window regulators "61 31 8 375 535 / 8 381 021" = switch group numbers, not regulators (regulators are group 51 33)
- ATF filter "24 11 7 571 227" = ZF 6HP26 (E60/E65) — fits no E46 transmission
- Drive belt "11 28 7 838 200" = E9x M3 (S65) A/C belt (correct main belt: 11 28 7 636 379, 6PK1538)
- RTAB "33 32 6 770 861" = invalid (correct: 33 32 6 770 786)
- Front control arms in `suspension/front/control-arms.mdx` "31 12 6 783 376/377" = that's the bushing kit PN + an invalid number (correct arms: 31 12 2 343 353 left / 352 right — the JSON has these right)
- Hood roundel "51 71 7 059 391" = wrong group (correct: 51 14 8 132 375)
- Radiators in `cooling/radiator.mdx` list the expansion-tank PN as the radiator; hose PNs shifted (17 12 7 510 952 is the upper hose, listed as lower; lower is 11 53 1 436 408 — JSON correct)
- Fan clutch "17 11 1 440 252" = nonexistent (correct: 11 52 7 505 302 — JSON correct)
- ZHP shift knob "25 11 7 519 669" ≠ known ZHP knob (25 11 7 896 886)
- `reference/parts/brake-parts.mdx` rotor PNs (34 11 6 864 906 / 34 21 6 864 044) don't match the verified 330i rotors (34 11 6 864 047 front / 34 21 6 864 052 rear — the JSON has the correct ones)
- `reference/parts/maintenance-parts.mdx` describes 83 21 2 365 946 as "TWS 10W-60 M factory fill" — it's TwinPower LL-01 5W-30 (the correct oil for the M54; TWS is S54-only)

**2. Features/architecture borrowed from other BMW generations:**
- Interior trunk release button (`body/exterior/trunk-lid.mdx`, `body/locks/trunk-lock.mdx`) — the E46 famously has none
- User-replaceable CR2032 fob battery + door-lock resync procedure (`body/locks/key-fob.mdx`) — E46 keys have a sealed VL2020 cell charged inductively by the ignition; different resync procedure
- Plastic convertible rear window with zipper (`problems/convertible-top.mdx`, `body/exterior/convertible-top.mdx`, `body/glass/rear-window.mdx`) — all E46 verts have bonded heated glass (plastic = E36)
- Window switches in door panels (`body/interior/door-panels.mdx`) — E46 switches are on the center console
- Mirror-integrated turn signals (`body/exterior/side-mirrors.mdx`) — never on E46
- iDrive TPMS reset (`wheels/tpms.mdx`) — no E46 has iDrive
- Battery registration requirement (`electrical/battery.mdx`) — IBS/registration began with E60/E90; no E46 procedure exists. Jump post is rear-left of engine bay, not right strut tower
- Separate footwell LCM module (`electrical/overview.mdx`, `modules/lcm.mdx`, `wiring/harness-repair.mdx`) — E46 uses the LSZ integrated behind the headlight switch; footwell water damage kills the GM5 (behind glove box), not a light module
- EWS "behind the glove box" (`modules/ews.mdx`) — that's E39; E46 EWS is above the pedals under the column
- MID display on K-bus (`wiring/k-bus.mdx`) — E38/E39 component
- "Mechatronic" internal TCM (`transmission/automatic/mechatronic.mdx`) — ZF 6HP-era concept; E46 EGS module is external in the E-box
- Screw-in rear brake pistons, shark-fin GPS antenna, swirl flaps ("N-series") on an M54 page

**3. Drivetrain attribution errors (repeated across many pages):**
- Manual gearbox called "Getrag S6S-420G" site-wide (`transmission/overview.mdx`, `manual/getrag-s6s-420g.mdx`, `manual/common-issues.mdx`, `overview/technical-specs.mdx`, `variants.mdx`, `production-changes.mdx`, `zhp-package.mdx`, `maintenance/diy/trans-fluid.mdx`). The 420G is the E46 M3/E39 540i 6-speed. The standard 330i box is the **ZF S5D 320Z (S5-31) 5-speed** — the ratios printed on the page are actually the ZF's. The GS6-37BZ 6-speed came only on ZHP and late Euro cars from ~2003. No 330i had a Getrag 5-speed. Fluid: 1.2L change / 1.3L initial (S5D 320Z), 1.5L (GS6-37BZ); plugs are 17mm hex, not 14mm Allen.
- Automatic history **inverted** in the docs: truth (verified via BMW catalog) is ZF A5S 325Z (5HP19) from 06/2000 to 03/2003, then GM A5S 390R (5L40-E) to 2006; all 330xi = GM. `transmission/overview.mdx` says "GM early / ZF later" (backwards); `gm-a5s-390r.mdx` says "earlier models"; `zf-5hp19.mdx` says "later models." The `fluid-capacities.json` assignments are correct. Fluids: ZF = Esso LT 71141 / Lifeguard 5 (not Lifeguard 6); GM = Texaco ETL 8072B / Dexron — never interchange. `maintenance/fluids.mdx` and `trans-fluid.mdx` present LT 71141 as the only ATF.
- Differential ratios all wrong (`transmission/overview.mdx`, `differential/overview.mdx`, `differential/ratio-guide.mdx`): actual 330i/Ci manual = **2.93**, automatic = **3.38**, ZHP & 330xi manual = **3.07**, 330xi auto = 3.38. The docs' 3.07-manual/3.46-auto/3.15-ZHP are all misassigned.
- `performance/engine/lsd.mdx` + `differential/lsd-options.mdx`: E46 M3 3.62 diff is **not** a bolt-in for the 188mm non-M case (M3 uses 210mm large case + different subframe/axles; M3 unit is the M Variable Lock, not a clutch LSD). Bolt-in path = Quaife/clutch unit inside the stock 330 diff.

**4. Fabricated-looking reference data:**
- Fuse chart (JSON + `reference/fuse-chart.mdx` + `electrical/fuses/*`): real E46 glovebox panel runs to ~fuse 71 (not 31 positions). Verified real assignments contradict it (fuel pump = F54 20A; blower = F37 40–50A; heated rear window = F68 30A — pages claim F21/F23/F20). The "simplified numbering on the fuse box cover" disclaimer describes a numbering scheme that doesn't exist.
- VIN prefixes (`overview/vin-decoder.mdx`): WBAEV334 is a 325i sedan, not 330Ci; 330i sedan = WBAEV53x (facelift)/WBAAV53x (pre-facelift); 330Ci = WBABN53x; convertible WBABS53x. Position 8 is not a market code.
- Paint codes (`overview/paint-codes.mdx`): Mystic Blue = A07 (not 382); 445 = Phoenix Yellow (listed as "Samoa Blue," which never existed); Orient Blue = 317 (not 744); Silver Grey A08 years inverted (2003–2006, not 1999–2003); Montego Blue A51 is an E90 color; Steel Blue 372 ran ~1998–2003.
- OEM wheel styles (`wheels/overview.mdx`, `wheels/oem-styles.mdx`): Style 68 is the 17" staggered M Double Spoke sport wheel (17×7.5 ET41 / 17×8.5 ET50), not a 16×7 base wheel; Style 44 is 17×8; Style 71 is an 18" double spoke; the E46 M3 wheel is Style 67 (18×8 ET47 / 18×9 ET26), not "Style 72 18×8/18×9 ET47/42"; Style 135 is cast, not forged. Base US 330i = 17×7 ET47 Style 73 with 205/50R17; Sport = staggered 225/45R17 front / 245/40R17 rear.
- Option codes: S639A = phone prep, not navigation prep (nav = S602/S606/S609).

---

## Detailed findings by area (condensed)

### Data files
- `torque-specs.json`: diff fill/drain plug 70 Nm → **65 Nm** (metal ring; 60 Nm O-ring is correct). Everything else spot-checked clean, incl. head bolts 40Nm+90°+90°, crank hub 410 Nm, oil pump nut LH thread, hub nuts 290/250 Nm, caliper torques.
- `fluid-capacities.json`: RWD diff 0.9L → **~1.1L** (188mm case; 0.9L is the 4-cyl 168mm case). Manual-trans entry should lead with the ZF S5D 320Z 5-speed (1.2L) as standard and drop "earlier 330i may have Getrag." 330xi 7.5L oil is per Bentley/early manuals but later manuals say 6.2L — worth a "fill 6.5L then verify on dipstick" caveat. Transfer case 0.24/0.16L ATF and both ATF entries verified correct.
- `part-numbers.json`: water pump 11 53 1 437 040 → **11 51 7 527 910** (listed PN is the thermostat assembly); cabin filter is a **single** filter, not "set of 2"; heater control valve 64 11 8 369 805 is correct but is a coolant valve, **not** an "auxiliary water pump." Verified correct: DISA 11 61 7 544 805 (genuinely 3.0L-only; 2.2/2.5 use ...806), rotors, control arms (353=L/352=R), FSR, filters, fluids, coolant, thermostat, fan clutch, expansion tank + supersession.
- `fuse-chart.json`: replace wholesale from a photographed E46 fuse assignment sheet.
- `fault-codes.json`: clean.

### engine/ (28 of 40 files with issues — highlights beyond the part numbers above)
- `overview.mdx`: MS43 stated for all cars — facelift M54s use Siemens MS45/MS45.1
- `drive-belts.mdx` + `maintenance/diy/drive-belt.mdx`: claims one serpentine belt — M54 has two (6PK1538 main + separate 4-rib A/C belt)
- `engine-mounts.mdx`: "one transmission mount" — there are two; 45 Nm claimed for trans mount nuts (~21 Nm M8)
- `cooling/auxiliary-fan.mdx`: fan is a pusher in front of the condenser, not behind radiator; fed by 50A glovebox fuse, not E-box F2/F3; 330i fans are DME-controlled variable speed (no resistor pack)
- `cooling/bleeding.mdx`, `coolant-flush.mdx`, `cooling-system-overhaul.mdx`: bleed screw is on the **expansion tank**, not the thermostat housing
- `exhaust/catalytic-converters.mdx`: 330i has two cats in **parallel** (one per 3-cyl bank), not pre-cat + main in series
- `exhaust/manifold.mdx` + `performance/engine/exhaust.mdx`: manifolds are tubular stainless (US: with integrated cats), not cast iron; no single-downpipe merge
- `exhaust/rear-muffler.mdx`: all 330i/Ci have dual tips standard
- `fuel/fuel-filter.mdx`: filter is under the driver's-side floor, not near the tank on the right
- `intake/idle-control.mdx`: M54 **does** have an ICV (13 41 1 435 846) — page claims it doesn't
- `intake/intake-manifold.mdx`: manifold is all-plastic (no aluminum lower); M54 has no swirl flaps
- `intake/maf-sensor.mdx`: healthy idle airflow ~3.5–6 g/s, not 15–20
- `vanos/double-vanos.mdx`, `how-it-works.mdx`: M54 VANOS runs on regulated engine oil pressure — **no internal high-pressure pump** (that's S54); adjustment ranges ~40°/25° crank, not 60°/40°
- `vanos/single-vanos.mdx`: single VANOS is two-position, not continuous
- `vanos/upgrade-options.mdx`: intake/exhaust use the identical solenoid 11 36 1 432 532; listed PNs invalid
- `vanos/diagnosis.mdx` + timing pages: 1–2s cold-start rattle is classically the chain tensioner; VANOS rattle is sustained at idle/~2k rpm — guidance inverted
- `fuel/injectors.mdx`: stock injectors ~247 cc/min (23.5 lb/hr), "258cc" unverified

### problems/ + maintenance/
- `problems/disa-valve.mdx`: DISA codes are P1512/P1513 (not P1523); flap is plastic with a metal **pin** that fails
- `problems/control-arms.mdx` + `suspension/front/control-arms.mdx`: FCAB bushings are separately replaceable (only ball joints are integral)
- `problems/ccv-valve.mdx`: manifold removal not required; M7 manifold bolts 15 Nm; omits the excessive-vacuum failure mode
- `problems/oil-leaks.mdx`: OFHG failure is age/heat, unrelated to filter changes
- `problems/pixel-fade.mdx`: cluster is 2 screws, not 4
- `maintenance/overview.mdx` + `diy/spark-plugs.mdx`: BKR6EQUP interval is 100k mi (not 60k/45–60k); plugs are pre-gapped multi-electrode — do not gap to "0.7–0.8mm"
- `maintenance/tools.mdx` + `diy/oil-change.mdx`: drain plug is 17mm hex (not 6mm Allen); filter cap is 36mm (not 32mm); no screw-type rear piston tool applies
- `diy/oil-change.mdx`: service reset procedure wrong (key position 1, hold trip button)
- `diy/cabin-filter.mdx` + `hvac/cabin-filter.mdx` + `hvac/overview.mdx`: E46 has **one** microfilter; "Mann CUK 3124-2" is the E65 set
- `diy/trans-fluid.mdx`: see drivetrain section; also 6HP26 filter kit doesn't fit
- `diy/cooling-system-overhaul.mdx`: pump has 4 bolts; multiple wrong PNs (see above)
- `diy/diff-fluid.mdx`: 70 Nm → 65 Nm

### electrical/ + hvac/
- LSZ/LCM architecture and EWS location (see systemic §2); fabricated fuse pages (see §4)
- `battery.mdx`: 80Ah is H7/Group 94R (not 48/H6); jump post rear-left; no registration
- `alternator.mdx`: Bosch **or** Valeo 120A (vendor matters — different regulators); `problems/alternator.mdx` PN is a MINI part
- `lighting/headlights.mdx`, `angel-eyes.mdx`: facelift xenons are bi-xenon (D2S high beam); sedan facelift is 09/2001 not 2003; OEM rings are fiber-optic fed by incandescent bulbs (CCFL = aftermarket)
- `fuses/relay-locations.mdx`, `starter.mdx`: no discrete starter relay — terminal 50 goes through the EWS
- `audio/navigation.mdx`: no shark fin on E46
- `hvac/ac-compressor.mdx`: Denso 7SBU16C on 6-cyl (Behr doesn't make compressors); PN listed is the 4-cyl Calsonic

### suspension/ + steering/ + wheels/ + body/
- Rear axle is the E36-derived central-link design (trailing arm + upper camber arm + lower toe arm = 3 arms/side) — "5-link" is E90 (`suspension/overview.mdx`, `rear/control-arms.mdx`)
- Front spring is concentric on the strut (two pages claim separate spring/shock)
- Caster spec ~5°47' non-M (docs give the M3's 7°30'); front camber **not** factory-adjustable (no eccentric bolt); TIS toe specs differ from doc values
- Front wheel bearing is a slide-on hub unit retained by a staked 290 Nm nut — nothing is pressed into the knuckle
- RTABs mount trailing arm to **body** brackets, not the subframe; rear springs need no compressor (drop the trailing arm)
- Front sway bar 23.5mm (24mm early/vert) — not 24.5mm; H&R front 27mm, rear 21mm only
- RACP crack inspection is from underneath/trunk floor, not under the rear seat
- Steering: rack ~15.4:1 (not 16.1); tie rods use nyloc nuts (no cotter pins); airbag screws are T30 Torx, not Allen; column adjusts for reach as well as rake
- Body: see systemic §2; also `alarm-system.mdx` conflates ultrasonic + tilt sensors and invents a disable button (real method: second press of lock while arming); `door-locks.mdx` misdescribes double-press as deadlocking; `shift-knob.mdx` — knob is press-fit, not threaded M12×1.25; headliner "coupe with top down"; `interior/steering-wheel.mdx` — no illuminated wheel (ZHP wheel is Alcantara M-Sport)
- Wheels: catalog errors in systemic §4; base 330i fitment (205/50R17) missing from tires table; US TPMS is indirect RPA/FTM, but Euro cars offered direct RDC

### overview/ + reference/ + resources/ + performance/
- History: 330i launched 06/2000 (not 1999); sedan facelift 09/2001 (2003 = coupe/vert only); ZHP launched 2003, factory-installed (not 2004, not dealer-installed); available on sedan/coupe/**convertible**, with automatic available; ~14,500 built (not 8,600); order code ZHP (ZPP = Premium Package); twin tips (not quad); Style 135 cast (not forged); convertible weighs ~150 **kg** (330 lb) more than coupe, not 150 lb
- `technical-specs.mdx`: 225hp/214lb-ft are US SAE numbers — factory rating 231PS/300Nm should be primary; "128 mph limiter" is the US all-season case (155 mph otherwise); MS45 omitted
- `reference/wiring.mdx`: BMW convention is red = KL30 constant, green = KL15 switched — doc has them swapped; E46 PT-CAN is a yellow-based pair, black ≠ ground (brown is)
- `resources/tools-software.mdx`: BimmerCode/BimmerLink do **not** support the E46 (K-line car; those apps start at E9x); INPA is diagnostics (coding = NCS Expert, flashing = WinKFP)
- `resources/forums.mdx`: R3VLimited is the E30 forum; `youtube.mdx`: Deutsche Auto Parts and Humble Mechanic are VW/Audi-focused
- `performance/engine/forced-induction.mdx`: VT1-535 is the S54/M3 kit; M54B30 ESS kits are TS1/TS2 twin-screw (320/345 crank hp ≈ 270–300 whp) — "330 whp @ 7 psi centrifugal" is wrong kit + inflated; overview's "300–350 whp supercharged" high by ~50
- `performance/chassis/brakes-upgrades.mdx` + `brakes/upgrades.mdx`: E46 M3 calipers are single-piston sliding — no factory 4-piston swap exists
- `performance/chassis/weight-reduction.mdx`: 330i manual ≈ 3,285–3,320 lb (~1,495 kg), not 3,400
- `brakes/abs-dsc.mdx`: RWD 330i (MY2001+) = ATE/Continental MK60; Bosch 5.3/5.7 = xi models (early RWD = MK20)
- `brakes/front.mdx`: rotor set screw 16 Nm (not 6); pad procedures omit wear sensors (front-left, rear-right)

---

## Verified correct (survived adversarial checking)
- Torque spec table (JSON) in near-entirety; suspension/brake torque values in prose
- Fault code table incl. BMW-specific P1xxx assignments and bank 1 = cyl 1–3 / bank 2 = cyl 4–6 convention
- Fluid table's ZF-vs-GM automatic assignments and both ATF specs; transfer case 0.24/0.16L ATF; 63L fuel tank; 8.4L coolant; 6.5L oil (RWD); 740g±25g R134a
- Part numbers JSON: DISA (and its "3.0L only" note), rotors, control arms, FSR, oil/cabin filter PNs, MTF-LT-2, coolant, thermostat, expansion tank + supersession, fan clutch
- M54B30 core specs (2979cc, 231PS/300Nm, 10.2:1, 1-5-3-6-2-4, 6,500 redline), 240mm clutch, 105 Nm flywheel / 24 Nm pressure plate, brake bleed order RR-LR-RF-LF, DOT 4 2-year interval, ZHP tire sizes and Style 135 dimensions

## Suggested next steps
1. Fix the 7 safety-risk items first.
2. Global part-number pass: revalidate every PN in MDX prose against RealOEM; where prose and `part-numbers.json` disagree, the JSON is usually right — consider making components read PNs only from the JSON.
3. Rewrite `transmission/` around the correct boxes (ZF S5D 320Z; A5S 325Z→A5S 390R at 03/2003) and correct all diff ratios.
4. Replace the fuse chart from a photographed in-car fuse assignment sheet.
5. Correct model history dates, VIN table, paint codes, and wheel style catalog from primary sources.
6. `astro check`/build after edits (sidebar slugs).
