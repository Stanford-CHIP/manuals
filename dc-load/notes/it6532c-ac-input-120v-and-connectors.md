# format=lab-notes-md

title: IT6532C AC input — 120V operation, input plug, and power cords
machine: dc-load
with: Ash
date: 2026-11-17
sources:
  - IT6500.md
  - ECH762R-XXP.md
  - itech-6500-images/IMG_7311.JPG
  - itech-6500-images/image-connector-ac.JPG

---

# IT6532C AC input — 120V operation, input plug, and power cords

## Synopsis

Lab conversation (follow up with Ash) about powering the ITECH IT6532C (80V / 240A / 6kW, two stacked power units) from US mains. It covered whether it runs on 120V, what the green AC input plug is, where to buy replacement plugs, and which cords to use.

## Conclusions

- **120V is OK. ITECH confirmed it directly to Ash (2026-11).** Output power is halved on 120V. For full power, use 220V±10% (or 380V±10% on three-phase models).
  - Manual: "IT6500C Series power supply can also work in 110V voltage circumstances. However, the output power is limited." [IT6500.md, Page 20]
  - On 110/120V, setting more output power than the limit trips **"Under Voltage Prot"** on the display. [IT6500.md, Page 56]
  - **On 120V, output power derates to exactly 1/2 of rated (6 kW → 3 kW).** Per ITECH, via Ash. The manual gives no number for the limit.
  - **Don't let this mislead you:** each unit's rear label reads **LINE 187Vac–264Vac, 50/60Hz, 3700VA MAX** (`itech-6500-images/IMG_7311.JPG`), and the IT6532C spec table lists 220V±10% only [IT6500.md, Page 121]. Both suggest 120V isn't supported. ITECH says it is, so go with ITECH.

- **Two cords are needed.** The IT6532C is two power units, and each has its own AC input. [IT6500.md, Page 20]

- **AC input connector:** each unit's rear panel has a green 3-position **L / N / ⏚** pluggable terminal block.
  - Chassis side (male pins, no screws): a Dinkle **ECH762R-03P**-style header, 7.62 mm pitch. [ECH762R-XXP.md, Page 1]
  - Wire side (screw terminals, female contacts, wire exits in-line), shown in `itech-6500-images/image-connector-ac.JPG`: **Dinkle EC762V-03P**. Digi-Key lead time was about 140 days (2026-11).
  - **In-stock substitute: Phoenix Contact 1777736** (COMBICON PC, 3-position, 7.62 mm, female, 180°, 41 A / 600 V UL, 8–24 AWG, Digi-Key 277-2435-ND). It's a different brand, so check that it seats snugly before connecting mains.
  - **Avoid** the Same Sky TBP05P1-762-03BE. It's only 15 A UL.

- **Cords (World Cord Sets, East Windsor CT, open-ended "power whips"):**
  - 240/208V: **6 ft NEMA L6-30P → open end, 10 AWG 3-conductor SJT, 30 A / 250 V, SKU L63000-K-072.NA**. Wire the two hots to L and N, and green to ⏚. At full power each unit draws ~18 A at 208V, so put the two units on **separate** 30 A circuits.
  - 120V: **NEMA 5-15P → open end, 14 AWG 3-conductor SJT, 15 A / 125 V**. Wire black → L, white → N, green → ⏚. Output is derated to 1/2 (see above).
  - Put ferrules on the stripped conductors before clamping them in the plug.
  - The World Cord Sets product pages don't say the cords are UL listed. Check the spec sheet, or build your own from a Hubbell HBL2621 (L6-30P) plug and 10/3 SOOW cable.

## Sources

- 110V operation, limited power — `[dc-load/IT6500.md, Page 20]`
- Under Voltage Prot on 110V — `[dc-load/IT6500.md, Page 56]`
- IT6532C AC input spec 220V±10% — `[dc-load/IT6500.md, Page 121]`
- Two power units, two cords — `[dc-load/IT6500.md, Page 20]`
- Header dimensions and ratings — `[dc-load/ECH762R-XXP.md, Page 1]`
- Rear-panel label and connectors — `dc-load/itech-6500-images/IMG_7311.JPG`
- AC input plug photo — `dc-load/itech-6500-images/image-connector-ac.JPG`
- 120V confirmation and 1/2 derating — ITECH, via Ash (2026-11). Not a frozen source.
- External (live, may change):
  - Dinkle EC762V-03P: https://www.digikey.com/en/products/detail/dinkle-corporation-usa/EC762V-03P/15520602
  - Phoenix 1777736: https://www.digikey.com/en/products/detail/phoenix-contact/1777736/2743636
  - L6-30P whip: https://worldcordsets.com/products/6ft-l630p-to-open-2in-roj025in-strip-30a-250v-black
  - 5-15P whips: https://shop.worldcordsets.com/shop/categories/15a-nema-515p-to-open-whips-pigtails-nacc
