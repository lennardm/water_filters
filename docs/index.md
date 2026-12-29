# Swapping a Kinetico Valve Controller for a Clack WS1TT

## A practical guide for Kinetico 4060 M/T, 4060s OD MAC and similar twin-tank systems

> **Updated 4 November 2026:** Added the piston swap needed for countercurrent (upflow) regeneration. The Clack WS1TT normally ships with the downflow piston (V3011), so for upflow it must be replaced with the upflow piston (V3011-01) and the controller set to Up Brine. See [Step 3](#step-3-configure-the-clack-ws1tt).
>
> **Corrected 29 December 2026:** Saturated brine takes about 360 g of salt per litre of water, not 265 g/L as this guide said before. If you mixed your test brine to the old figure, repeat the bucket test. Also corrected: the extra salt used by downflow, the power supply, and how the brine draw time depends on the salt dose. Added: [how to work out the softening capacity](#softening-capacity-of-each-bottle).

---

## Background & Why This Guide Exists

Kinetico water treatment systems are well-engineered and long-lasting — but their valve heads are proprietary, expensive (€400–1000+), and difficult to source in Sweden/Europe as spare parts. When the valve controller fails, many owners are told to replace the entire system. Maintenance kits can be found on eBay, but these might not be made for the valve controllers of the 4060 system, which has two more spring-loaded valves. These spring-loaded valves are one issue that caused a failed rinse after the backwash in our system, resulting in salt water coming into the house each time a regeneration was done. Because of this, and because the filter itself was properly filtering the water (other than the salt water), I decided to change the Kinetico valve head to a **Clack WS1TT**.

This guide explains how to replace the Kinetico valve head with a **Clack WS1TT**, an industry-standard twin-tank control valve that is widely available, fully documented, and inexpensive to service. The Clack WS1TT can replicate all regeneration functions including countercurrent (upflow) regeneration. However, **downflow regeneration is the more commonly available configuration** and works well in practice with only a modest reduction in salt efficiency. 

> ⚠️ This guide was developed based on the swap on a **Kinetico 4060 M/T** (anion/cation mixed-bed resin + Macrolite upper tanks). Most principles apply to other 4060s variants. Always verify specifications for your specific model.

This guide is provided for free, and reflects what I have done to make it work. Do your own research! AI chat + searching tools like Perplexity are very useful. I can't take responsibility for the correctness of this guide, nor of any problems you may have when doing it yourself.

---

## Understanding Your Kinetico System

Before starting, identify your model. The main variants are:

| Model | Upper tanks | Lower tanks | Service flow | Regen flow |
|---|---|---|---|---|
| 4060s OD MAC | Macrolite (5 micron filter) | Standard cation resin | Downflow | Countercurrent (upflow) |
| 4060s OD AC | Activated carbon | Standard cation resin | Downflow | Countercurrent (upflow) |
| 4060 M/T | Macrolite | Anion/cation mixed resin | Downflow | Countercurrent (upflow) |
| 4040s OD | Fine mesh cation resin | Activated carbon | Upflow | Countercurrent |

**All these models use countercurrent regeneration** — brine flows opposite to the normal service flow direction. This is more salt-efficient, but matching it on the Clack side requires **swapping the main piston for the upflow piston** (see below).

### Key Kinetico specs (4060s OD MAC / 4060 M/T)

| Parameter | Value |
|---|---|
| Tank size (upper) | 2× 8" × 17" |
| Tank size (lower) | 2× 8" × 24" |
| Backwash flow control | 3.00 GPM (4060s OD MAC) |
| Brine refill flow control | 0.40 GPM |
| Salt dose per regen | ~4.4 lbs / ~2.0 kg (countercurrent optimised) |
| Regen volume | 65 gallons / 246 litres |
| Regen time | 40 minutes |
| Venturi throat (OD MAC) | Orange, part 10060 |
| Venturi throat (M/T) | Likely white — confirm on your unit |

---

## Upflow vs Downflow Regeneration — Important Decision

> ⚠️ **Check your specific Clack manual regarding field conversion between upflow and downflow.**
> Some valve models are not convertible; others are. With the WS1TT CI (as of the manual dated 3/14/2022 (Form No. V3115-TT),
> page 22), field conversion **is** possible as long as the software supports Up Brine. To convert
> to upflow you need to: swap in the upflow piston (V3011-01), move the injector to the UP port,
> plug the DN port, and set the controller to Up Brine. A mismatch of piston and software setting
> will result in hard water bypass during service.

| | Upflow (countercurrent) | Downflow (co-current) |
|---|---|---|
| Matches Kinetico regen direction | ✅ Yes | ❌ No |
| Salt efficiency | Higher (~4.4 lbs/regen) | Lower (~5–5.5 lbs/regen) |
| Main piston | Black/amber two-tone, V3011-01 | Solid amber, V3011 |
| Injector port | UP port | DN port |
| Injector (8" tank) | A (black) | C (violet) |
| Controller setting | Up Brine | Dn Brine |
| Availability | Requires piston swap — order V3011-01 separately | Standard — widely available |

**Practical recommendation:** To match the Kinetico countercurrent regeneration, order the upflow piston (V3011-01) together with the valve and swap it in before installation (see Step 3). If you cannot get the piston, downflow works well and is the pragmatic choice — the salt efficiency difference is ~15–25% more salt per regen, which is acceptable for most home installations.

---

## Tools & Parts Required

### Clack WS1TT parts to order

- **Clack WS1TT CI control valve** — CI controller supports both directions via Up Brine / Dn Brine setting
- **Upflow piston V3011-01** (for countercurrent regeneration only) — the valve is normally supplied with the downflow piston (V3011), so order the upflow piston separately unless your supplier ships the valve pre-configured for upflow
- **DLFC (Drain Line Flow Control) disc: 3.0 GPM** — matches Kinetico backwash spec
- **Injector:**
  - Upflow: **A (black)** for 8" tanks
  - Downflow: **C (violet)** for 8" tanks
  - Have the next size available as backup
- **BLFC (Brine Line Flow Control): 0.40 GPM** — may be built into brine valve assembly; confirm on your unit
- Standard O-ring/seal kit for WS1TT
- Plug-in power adapter, 230V (EU) version, if not included
- Bypass valve (if not included)

### Tools
- Adjustable wrench / pipe wrenches
- Bucket (10–20 litres) for brine draw test
- Salt for one regeneration (2–3 kg) to make saturated brine for testing (~360 g salt per litre of water, about 26% salt by weight)
- Stopwatch
- Measuring jug

---

## Step 1: Benchmark the Kinetico Venturi Before You Remove It

This is the most important step. Rather than guessing injector size, **measure the actual brine draw rate of your Kinetico valve** so you can match it exactly on the Clack.

1. Make the **saturated brine for one regeneration** in a bucket: your salt dose at ~360 g of salt per litre of water. That is 2.0 kg in 5.6 litres, or 3.0 kg in 8.3 litres. Stir until all or nearly all of the salt has dissolved
2. Connect the Kinetico valve's brine inlet to the bucket
3. Run the system at normal operating pressure with the Kinetico valve in **brine draw cycle**
4. **Measure:** volume drawn per minute (litres/min)
5. **Measure:** total draw time until air is sucked in (all brine exhausted)
6. Note: above ~40 PSI (2.75 bar) the venturi draw rate plateaus, so exact pressure is not critical for this test

> **Why this matters:** The Clack injector controls brine draw rate. If you choose an injector that draws too fast for anion/cation resin, regeneration will be incomplete. Matching the Kinetico rate gives you a proven starting point.

Also note the **venturi throat colour** when disassembling the Kinetico valve:
- Orange = standard cation/Macrolite variant (part 10060)
- White = smaller orifice, likely M/T or similar variant (part 1043)
- White suggests slower draw rate → confirms conservative injector sizing is correct

---

## Step 2: Identify the Correct Clack Injector

Cross-reference your measured brine draw rate (litres/min) against the Clack WS1TT injector flow rate table in the service manual.

For **8" tanks**, the WS1TT manual table recommends:

| Config | Injector | Colour | Port |
|---|---|---|---|
| Upflow regen | A | Black | UP port (plug DN) |
| Downflow regen | C | Violet | DN port (plug UP) |

**For anion/cation mixed resin (M/T model):** slower brine draw is preferable for better ion exchange contact time. Do not upsize the injector even if draw seems slow — lengthen the brine draw time instead. (The BLFC does not help here: it only controls the refill of the brine tank.)

**Cold water note (5–10°C):** Cold water is more viscous, slightly reducing draw rate vs rated values. In upflow mode, it also increases hydraulic pressure on the resin bed — do not oversize the injector. In downflow mode this is less of a concern.

---

## Step 3: Configure the Clack WS1TT

### Physical configuration — Downflow (standard availability)

1. Verify the **solid amber downflow main piston (V3011)** is installed
2. Install **C (violet) injector** in the **DN port**
3. Install a **plug** in the UP port
4. Install the **3.0 GPM DLFC disc** in the drain line fitting
5. Install or verify the **0.40 GPM BLFC** in the brine line fitting

### Physical configuration — Upflow (countercurrent, matches Kinetico)

1. **Replace the main piston with the upflow piston (V3011-01)** — see the procedure below. Check the piston colour: the downflow piston (V3011) is solid amber, the upflow piston (V3011-01) is black/amber two-tone.
2. Install **A (black) injector** in the **UP port**
3. Install a **plug** in the DN port
4. Install the **3.0 GPM DLFC disc** in the drain line fitting
5. Install or verify the **0.40 GPM BLFC** in the brine line fitting

#### Swapping the main piston

Do this on the bench before installation, or with the water supply shut off and the valve depressurised. Follow the drive cap / piston service instructions in the WS1TT service manual (Form No. V3115-TT); in outline:

1. Unplug the power and remove the valve's front cover
2. Remove the drive assembly (motor and drive bracket) to get at the drive cap assembly
3. Unscrew the **drive cap assembly** (counter-clockwise) and pull it out together with the piston rod and main piston
4. **Unsnap the downflow piston (V3011)** from the piston rod and **snap on the upflow piston (V3011-01)**
5. Inspect the seals and spacers in the valve body bore while it is open, and lightly lubricate O-rings with silicone grease only
6. Push the drive cap assembly back in, screw it down hand-tight, and refit the drive assembly and cover
7. Restore power and set the controller to **Up Brine** as described in the manual (see Controller programming below)

> ⚠️ **The piston, the injector port and the controller setting must all match.** Upflow piston + injector in UP port + **Up Brine**, or downflow piston + injector in DN port + **Dn Brine**. Swapping the piston without changing the controller setting (or vice versa) gives hard water bypass during service and incorrect regeneration.

### Controller programming (CI controller)

Enter master programming mode and configure:

| Parameter | Downflow setting | Upflow setting |
|---|---|---|
| Brine/slow rinse cycle | **Dn Brine** | **Up Brine** |
| Backwash time | ~10 min | ~10 min |
| Brine draw time | From bucket test | From bucket test |
| Slow rinse time | 45–60 min (anion resin needs longer) | 45–60 min |
| Refill time | Calculated by the valve from the salt dose | Calculated by the valve from the salt dose |
| Salt dose | ~5–5.5 lbs / 2.3–2.5 kg | ~4.4 lbs / 2.0 kg |
| Softening capacity (M/T) | ~40 m³·°dH at this dose | ~40 m³·°dH at this dose |

> **Salt dose:** the doses in the table follow Kinetico's own 2.0 kg, plus 15–25% for downflow. You can use more salt to get a higher capacity, as we do (see below), but the brine draw time and capacity must then be set for that dose too.

> **Refill time:** the valve works this out from the salt dose you enter. To check it: litres of water = salt dose in kg ÷ 0.36, and at 0.40 GPM (1.5 L/min) that takes about 3.7 minutes for 2.0 kg and 5.5 minutes for 3.0 kg.

> **Brine draw time:** Use your bucket test result — total minutes until the brine is exhausted. This only holds if the bucket held the brine for the dose you program. Otherwise, divide the litres of brine for your dose by the measured draw rate.

> **Slow rinse:** For anion/cation mixed resin, slow rinse after brine draw is critical. Set generously (45–60 min) to ensure full displacement of spent brine regardless of upflow or downflow configuration.

### Softening capacity of each bottle

The controller needs to know how much hardness one bottle can remove before it has to regenerate. That depends on the volume of **cation** resin and on the salt dose. The mixed resin in our M/T is about 30% anion resin, which does not soften, so of the roughly 20 litres of resin in each bottle, 14 litres are cation resin. Going by the Kinetico specs, those 20 litres fill the bottle completely, with no free space for the resin to expand. That surprised us too, as softener tanks usually have some.

| Salt per regen | Softening capacity | Salt per litre of cation resin | Resin capacity | Total |
|---|---|---|---|---|
| 1.2 kg | **33 m³·°dH** | 86 g/L | 0.85 eq/L | 11.9 eq |
| 2.0 kg | **41 m³·°dH** | 143 g/L | 1.05 eq/L | 14.7 eq |
| 3.0 kg | **51 m³·°dH** | 214 g/L | 1.30 eq/L | 18.2 eq |

The 2.0 kg row is worked out from the other two. For downflow, use the same row for 2.3–2.5 kg: the extra salt makes up for the lower efficiency, so do not count it as extra capacity.

For another resin volume or salt dose:

1. Divide the salt dose by the litres of cation resin, and estimate the resin capacity (eq/L) from the table. Doses in between give a capacity in between.
2. Multiply the resin capacity by the litres of cation resin. This gives the total in eq.
3. Divide by 0.357. This gives the softening capacity in m³·°dH.
4. Divide that by your water hardness in °dH. This gives the m³ of water between regenerations.

**Our setting:** we use 3 kg of salt instead of the 2.0 kg above, so the capacity is set to about 50. With water of 19 °dH, that is about 2.6 m³ per run. We also have the valve regenerate at least every 4 days, and that limit comes first unless we use more than about 650 litres a day.

> ⚠️ **Two easy mistakes make the capacity look about 2.5 times too large. We made both at first.** 1 °dH is 0.357 meq/L; the figure 0.178 that you will also find is in mmol/L, and calcium and magnesium carry two charges. And do not add anything extra for upflow: Kinetico's own figure (14,883 grains from 2.0 kg of salt on about 20 litres of standard cation resin, or 0.97 eq/L) already includes that benefit. A 4060s OD MAC, with all 20 litres cation resin, therefore gets about 54 m³·°dH from 2.0 kg, not 41. If the capacity is set too high, hard water gets through before the valve regenerates.

---

## Step 4: Plumbing

The WS1TT connects with standard 1" or 1¼" fittings. The Kinetico system used 1¼" custom adapters (E-clip style) — adapt to standard threaded or compression fittings to suit your plumbing.

| Kinetico port | Clack WS1TT equivalent |
|---|---|
| Untreated water inlet | Inlet port |
| Treated water outlet | Outlet port |
| 2nd tank connection ports | In/Out Head connections |
| Brine line (0.375" tube) | Brine line fitting (adapt as needed) |
| Drain (0.5" tube) | Drain fitting + DLFC |

---

## Step 5: Commission and Verify

1. **Restore water supply** slowly and check for leaks
2. **Manually initiate a regeneration cycle** from the controller
3. During brine draw, **time the draw** and compare to your Kinetico benchmark
4. Check drain flow during backwash — should match ~3.0 GPM (11.4 L/min)
5. After first regeneration, **test outlet water hardness** to confirm resin is fully regenerated
6. Monitor for 2–3 regen cycles and adjust brine draw time or salt dose if needed

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Hard water breakthrough | Insufficient brine contact time | Extend slow rinse time; check injector size |
| Hard water shortly before a regeneration | Softening capacity set too high | Recalculate the capacity (see Step 3) |
| Resin not regenerating fully | Brine draw time too short | Increase brine draw time in controller |
| Excessive water to drain | Backwash time too long or DLFC too large | Reduce backwash time or swap DLFC to 2.5 GPM |
| Bed channelling / resin in outlet | Backwash flow too high | Reduce DLFC to 2.5 GPM and re-test |
| Brine tank not refilling | BLFC blocked or wrong salt dose setting | Check BLFC disc; verify salt dose in controller |
| Hard water bypass during service | Piston / controller setting mismatch | Verify upflow piston (V3011-01) + Up Brine, or downflow piston (V3011) + Dn Brine — never mix |

---

## Notes for Swedish / Nordic Installations

- Groundwater with pump + pressure vessel (hydropress): pressure cycles between cut-in and cut-out. The Clack venturi draw rate plateaus above ~2.75 bar so this does not affect brine draw consistency.
- Cold groundwater (5–10°C) slightly reduces brine draw rate vs. rated values. In upflow mode, do not oversize the injector as cold dense water increases hydraulic pressure on the resin bed.
- Kinetico spare parts are difficult to source in Sweden. Clack parts (injectors, DLFC discs, O-ring kits, pistons) are available from multiple European water treatment suppliers for a few euros each.
- The Clack WS1TT needs a **230V outlet** nearby for its plug-in power adapter. Unlike Kinetico, it is not water-powered. The adapter supplies the valve with low voltage, so never connect the valve itself to 230V. Order the 230V (EU) version of the adapter that suits your control board.

---

## Summary Checklist

- [ ] Identify your Kinetico model (4060 M/T, 4060s OD MAC, etc.)
- [ ] Decide: upflow or downflow regen (upflow = more efficient and matches Kinetico; downflow = no piston swap needed)
- [ ] Choose the salt dose (2.0 kg upflow, 2.3–2.5 kg downflow, or more for a higher capacity)
- [ ] Benchmark Kinetico brine draw rate with the brine for that dose (bucket test)
- [ ] Note venturi throat colour from spare/old Kinetico head
- [ ] Order Clack WS1TT CI
- [ ] For upflow: order the upflow piston (V3011-01) and swap it for the standard downflow piston (V3011)
- [ ] Check that there is a 230V outlet nearby, and that the power adapter is included
- [ ] Order 3.0 GPM DLFC disc
- [ ] Order correct injector: A/black (upflow) or C/violet (downflow)
- [ ] Verify 0.40 GPM BLFC in brine valve assembly
- [ ] Install injector in correct port; plug the other port
- [ ] Set controller to Up Brine or Dn Brine to match the installed piston
- [ ] Set the salt dose in the controller; the valve calculates the refill time
- [ ] Program brine draw time from bucket test result, for the same dose
- [ ] Set slow rinse to 45–60 min (anion/mixed resin)
- [ ] Work out the softening capacity of each bottle for that dose and set it in the controller
- [ ] Verify first regeneration cycle and test water quality

---

*Guide developed based on Kinetico 4060 M/T / 4060s OD MAC service documentation and the Water Specialist WS1TT Drawings and Service Manual. Always consult the full Clack WS1TT CI Programming Manual for complete parameter descriptions.*

*© Lennard Mooij, 2026. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
