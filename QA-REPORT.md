# Page QA report

## as3000tips.html

**Fixed**

- Search matched raw HTML markup (e.g. 'span', 'tip-value', 'class' matched almost every tip); now strips tags before matching and trims the search term
- Tip 1: 5% voltage drop wording corrected to total from point of supply to any point (consumer mains + submains + final subcircuits), Clause 3.6.2
- Tip 5: main earthing conductor minimum corrected to 6 mm2 copper (removed incorrect 4 mm2/16 mm2 Al claim)
- Tip 32: bathroom bonding corrected to 4 mm2 Cu equipotential bonding of conductive water piping (was 2.5 mm2 'supplementary bonding')
- Tip 43: max Zs 1.15 ohm qualified as 20A C-curve with B-curve 2.30 ohm, reference changed from Table 2.3 to Table 8.1
- Tip 71: equipotential bonding conductor minimum corrected to 4 mm2 Cu, clause 5.6.2 (was 6 mm2, 5.5.2)

**Open issues**

- Several tips appear non-AS/NZS 3000 or doubtful and need SME review: #55 two 20A kitchen circuits (not an AS3000 requirement), #62 pool 1.25 m wiring clearance (AS3000 uses pool zones 0/1/2), #61 conduit fill 53/31/40% (NEC values, not AS3000), #36 2 m flexible cord limit, #73 overload <= FLC x1.1, #75 support spacings, #50 earth stake 16 mm diameter (AS3000 Table 5.2 ~12 mm copper-clad), #11/#44 switchboard clearance figures, #2 duplicates #1
- Many clause numbers likely don't match AS/NZS 3000:2018 numbering (e.g. 2.10.x clearances, 3.9.2.x subclauses, 4.19.3); clause deep-links to as3000viewer may land on wrong/nonexistent anchors
- Tip #37 and #61 duplicate conduit fill with conflicting sources (AS 2053 vs Appendix C)
- No confirmed headless console errors; layout OK at 390px (no horizontal scroll)

## as3000viewer.html

**Fixed**

- Go-to-page silently ignored blank/0/negative/out-of-range entries; it now shows a toast 'Enter a page between 1 and 608' and adds max=608 to the input
- Status bar never showed the requested page, and on file:// the iframe fallback reload reset it to 'Document ready'. Status now shows 'Page N' and the load handler keeps it when a navigation is pending
- Inbound #cl-X hash was parsed again on every fallback iframe reload. Opened via a clause link (cross-origin file:// iframe), any later page or clause navigation jumped back to the inbound clause. It is now handled only once
- No mobile layout: at 390px the 290px sidebar left about 100px for the document. Added a media query at 600px or less that stacks the sidebar above the viewer (max 38vh)

**Open issues**

- Under file:// Chromium treats the iframe as cross-origin, so findClausePage/refreshBadges cannot read the document. Badges use the static page map and every navigation reloads the iframe with a hash instead of smooth-scrolling. This works but is slower; it needs serving over http or a same-origin setup
- Sub-clause deep links (e.g. #cl-5.7.2) only resolve to the parent clause page when the iframe is cross-origin
- The TOC search only matches clause titles, not the document's full text

## busbarsizing.html

**Fixed**

- Short-circuit withstand used k = 13 (Cu) / 8.5 (Al) A/mm²·√s, about 10× too low, so sizing was driven by a false SC limit. Changed to the adiabatic values k = 143 (Cu) and 94 (Al) A·√s/mm², and corrected the matching text in the design notes.
- The temperature-rise result showed a literal '&deg;C' because it was written with textContent. It now shows °C.
- The busbar size result showed a literal '&times;' through textContent. It now shows ×.
- No input validation: a blank, zero or negative design or fault current, or an ambient at or above the max operating temperature, gave NaN or nonsense results. The page now shows a warning toast and stops.
- The SC withstand result and the CSV export were labelled 'kA/1s' but use the selected fault duration. The labels now say so.
- At 390px the reference table made the page scroll sideways (scrollWidth 491). The table is now in an overflow-x:auto wrapper.

**Open issues**

- After a blocked (invalid) calculation, the previous results stay on screen.
- Temperature derating uses sqrt(ΔT/30). Practice (DIN 43671) is closer to (ΔT/30)^0.61.
- Aluminium uses the copper size table × 0.6, and the reference table title still says 'Copper'.
- The proximity factors for 2–4 bars are generic approximations. They ignore bar spacing, orientation, AC skin effect and enclosure derating (IP rating or ventilation).
- When nothing fits, the result falls back to 4×200×10 and shows a temperature rise far above the limit (e.g. 10800°C). The fail note covers it, but the number is misleading.
- The ambient field's min/max limits (20–55) are not enforced.

## cableschedule.html

**Fixed**

- The CSV header row printed raw HTML entities ('Cores &times; Size', 'Earth (mm&sup2;)'). It now uses plain text.
- The CSV had no UTF-8 BOM, so Excel garbled the '²' in core sizes. A BOM is now added.
- The default earth size was 16mm² for the default 4C+E 16mm² cable. AS/NZS 3000 Table 5.1 gives a minimum of 6mm² Cu for a 16mm² active, so the default is now 6.
- The Length field accepted negative values. It now has min=0.
- The export download URL was never released (minor memory leak). It is now revoked after the download.

**Open issues**

- The Earth size does not update when the Cores x Size selection changes, so the earth can be wrong for any other cable size.
- The 'Custom' size option gives no field to type the size into.
- Voltage Drop is a free-text field. It is not calculated and not checked against the 5% limit.
- Row data is inserted into the page via innerHTML without escaping. There is no risk today because rows are only created with internal data, but it would become one if import or saved schedules are added.
- The schedule is lost on page reload because nothing is saved.
- Deleting the last row lowers the row counter, so the next auto-generated tag can repeat an existing tag if rows were edited.

## cablesizing.html

**Fixed**

- Grouping factor off by one: the array started [1.00, 1.00, 0.80...], so 2 grouped circuits got 1.00 instead of 0.80 and every higher count was shifted. Removed the duplicate entry and padded the array to 20.
- Undersizing: when no size up to 240 mm² met the current rating, the code still took the voltage-drop size (e.g. 1000 A gave 4 mm²). It now raises the out-of-range alert when either criterion has no size. Before, if only voltage drop had no size, the result passed silently while exceeding the VD limit.
- When the out-of-range alert fires, the old result and export data are now cleared instead of being left on screen.
- A negative or zero grouping count made the factor undefined, which produced NaN. It is now clamped to at least 1.
- A max voltage drop of 0 or below is now rejected.
- The '% margin' text showed derated capacity as a percent of load (169%) instead of the margin (69%). Fixed.

**Open issues**

- At 390px the page scrolls sideways (scrollWidth 482). The cause is the shared nav tabs (style.css / nav markup), not this page.
- The ampacity and resistance tables are simplified approximations and are not traceable to specific AS/NZS 3008.1.1 tables. There is no reactance in the voltage drop (R only, at 75°C, while the label says 75°C for V90/XLPE). 300-630 mm² are in STANDARD_SIZES but have no data. The temperature derating values (0.41 at 55°C) look aggressive for 90°C insulation. All of these need an engineering data review.
- Out-of-range errors use alert() instead of OmniToast like the rest of the page.

## cabletraysizing.html

**Fixed**

- New cable rows defaulted the size dropdown to '--', so diameter and weight stayed blank and Calculate on the default row did nothing except show 'Add at least one cable entry'. The first preset size is now selected automatically.
- The derating 'Circuits' count used the total number of cables, so in trefoil arrangement each single-core cable counted as its own circuit and the grouping factor came out too low. Trefoil now counts circuits as ceil(cables/3).
- A negative spare capacity was accepted and shrank the required tray width. It is now held between 0% and 80%, matching the input's min and max.
- A negative cable weight was accepted and reduced the total load. It is now floored at 0.
- When the bundle height was over 100 mm (for example stacked large multicores), the depth was silently capped at 100 mm. The result now shows a warning.
- In vertical riser mode the fill-bar label said '% of usable width' when the figure is an area fill. It now says area.

**Open issues**

- At 390px the page scrolls sideways (scrollWidth about 480px). The overflow comes from the shared nav tabs in style.css/index chrome, not from this page, so it is out of scope.
- In horizontal mode the Fill % column in the tray options table leaves out the reserve, but the headline fill figure includes it. The two figures don't match and this may confuse users.
- Not verified against manufacturer datasheets: the cable OD and weight presets are approximate, and the tray kg/m figures are generic.
- The derating tables are approximate and use labels like 'Table 22/23'. They should be checked against the actual AS/NZS 3008.1.1:2017 Tables 22-26, which depend on tray type (perforated or ladder), spacing and number of trays. The arrangement factors also ignore tray type entirely.
- The CSV export takes the first 5 columns from a schedule that has 7 headers, and its 'Result' cell is a flattened text blob.

## cableweight.html

**Fixed**

- The page threw a SyntaxError because `const length` was declared twice in calculateWeight(). The whole script failed to load, so Calculate and Export did nothing. Removed the second declaration so the validated OmniValidate.parseNum value is used.
- Replaced the blocking alert() for configurations not in the data (aluminium below 16 mm²) with an OmniToast warning that says aluminium starts at 16 mm².

**Open issues**

- Aluminium sizes 1.5 to 10 mm² are still offered in the size dropdown even though there is no data for them. Selecting one only shows a warning; the options are not filtered.
- A blank length silently falls back to 100 m. A zero or negative length shows a toast but leaves the previous result on screen, which looks stale.
- Very large lengths (for example 1e9 m) are accepted with no upper limit or thousands separators.
- The labels say 'Unarmoured (V90)' and 'NYY / SWA'. NYY is an unarmoured DIN cable, and AS/NZS 3000 support spacing is not in Table 4.1. Both point to reference text that needs review.
- The weight table looks synthetic: weights go up by a fixed amount per extra core. The data source links are generic manufacturer home pages, not real datasheet citations. Single-core 'armoured' copper using SWA is also non-standard for AC (single-core cables use AWA).

## conduit.html

**Fixed**

- 'Fill Used' / 'Worst Fill' showed the percentage of the fill allowance, not the percentage of the conduit's internal area, but sat next to 'Fill Limit 40%'. For example, 3 x 240 mm² in a 100 mm conduit showed 65.6% (about 26.2% x 1/0.40), which looked like a breach. In finaliseBin it now reports cable area / conduit internal area (26.2%), and the old ratio is kept as allowanceUsedPercent. Ranking and the alternative-layouts table now use the true fill %.

**Open issues**

- At 390px the page scrolls sideways (scrollWidth 418) because the shared nav tabs in style.css overflow. This is a shared file, so it was not fixed here.
- The fill factors 53/31/40% match NEC Chapter 9 Table 1. The page cites AS/NZS 3000:2018 Appendix C Table C2, and that citation should be checked. AS/NZS 3000 gives conduit fill only as informative guidance (the cable-count tables in Appendix C).
- Negative or non-integer cable counts are silently treated as 0 or truncated, with no validation message.
- The cable outside diameters and conduit internal diameters are generic values with no named source (manufacturer, or AS/NZS 2053 heavy/medium duty). The page has no conduit class selector.

## ctsizing.html

**Fixed**

- Added input validation to calculate(). A blank, zero or negative supply current, load % or burden/length used to fall back to a 3000/5 CT, or to show NaN or nonsense results. These inputs are now rejected with a toast.
- The 'High cable burden' advice told the user to go from 6 mm² to 6 mm² when 6 mm² was already selected. It is now only shown when a larger cable size is available.

**Open issues**

- Supplies above 3000 A still pick 3000/5 and only show an 'overloaded' warning. The page should offer larger ratios (4000/5, 5000/5) or block this case.
- The CT primary is always chosen to be at least the supply rating. For revenue metering it is often better to size the CT to maximum demand, using the extended-range (120-200%) ratings of class S CTs. The current choice is a design decision, so it was left alone.
- Cable burden uses copper resistivity at 20 °C (0.0178). At operating temperature (about 0.0214 at 75 °C) the burden is about 20% higher, so the result is slightly unconservative.
- At 390 px the page scrolls horizontally (scrollWidth 522) because of the shared nav tabs in style.css/index. This is outside the scope of this page.
- The page does not check minimum burden. Electronic meters (about 1 VA) on a 15 VA class 0.5 CT can fall below 25% of rated burden, where IEC 61869-2 accuracy is not guaranteed.

## designcert.html

**Fixed**

- User text was inserted into the certificate as raw HTML, so characters like < and & broke the markup or let markup through. All fields are now escaped, and line breaks in the scope and assumptions boxes are kept.
- The default date came from valueAsDate = new Date(), which uses the UTC date. In Australia that gave yesterday's date before about 10-11am local time. It now uses the local date.
- There was no check on maximum demand or prospective short-circuit current, so blank, zero or negative values went straight onto the certificate. Both must now be positive numbers.
- At 390px the certificate overflowed sideways because the label and value had fixed minimum widths (200px and 300px) and the signature block was two columns. On narrow screens these now stack.
- The Export CSV button showed up in the printed or PDF certificate. It is now hidden when printing.
- The CSV export left out supply voltage, maximum demand, prospective short-circuit current, the standards list and the assumptions. They are now included.

**Open issues**

- The standards list is out of date: it shows NCC 2022 with no year on AS/NZS 3008.1.1 or AS/NZS 61439. The certification wording is generic and does not match any state's statutory form. Both need a decision from the product owner, so I left them as they are.
- Generated certificates are not saved anywhere, so reloading the page loses everything entered.

## discrimination.html

**Fixed**

- No input validation: blank, zero or negative values gave NaN or Infinity ratios and a misleading PASS or FAIL. It now shows an 'Invalid input' error box.
- The upstream MCCB Ir setting (×In) was read but never used. The overload rating ratio now uses the effective Ir = In × setting (clamped 0.4–1.0), not the frame rating.
- The short-circuit check ignored the prospective fault level, even though its message said 'at this fault level'. It now passes when the fault current is below the upstream instantaneous pickup, because the upstream instantaneous trip won't operate.
- At 390px the rules-of-thumb ref-table pushed the page past the screen edge (scrollWidth 418). It now scrolls on its own below 600px.

**Open issues**

- Fuses are modelled with a fake 'instantaneous' band (3–6×In), which isn't how fuses work. Fuse-to-fuse and fuse-to-MCB results are hard-set to pass, with no I²t check.
- The MCCB instantaneous tolerance is modelled as +0/+20%. Real tolerance is usually ±20%, so the low end is set too high (not conservative).
- The downstream breaking capacity isn't entered or checked. Only the upstream kA is compared against the fault level.
- When the upstream device is an MCB, the 1.6:1 'marginal' band still counts as overload OK, which may be optimistic for MCB/MCB pairs.
- The CSV export only dumps the first 200 characters of the result text, not the inputs.
- Labels show raw codes such as 'MCB_C' and 'HRC', not friendly names. The 'NH fuse' option is missing from the downstream list.
- The top-tabs nav (shared, not in this page) is wider than 390px. It wasn't changed because it isn't page-specific.

## diversity.html

**Fixed**

- calcMultiDwelling had no input validation. A blank, zero or negative unit count or load per unit gave NaN or Infinity results, and a blank common or central load turned the whole result into NaN. It now shows a validation message, and a blank common or central load counts as 0.
- showTab relied on the implicit global `event`, which errors in browsers without window.event. It now checks for window.event before using it.

**Open issues**

- The engineering method doesn't match the standard. The multi-dwelling calc averages the Col 3/4/5 factors and applies that one average to a single 'load per unit' figure. AS/NZS 3000 Table C1 assesses each load group separately, using its own per-group rules for blocks of living units. The hard-coded 'factor' table is also only an approximation, not real C1 values, so results can be badly off. Fixing this needs a rewrite of the method, which I judged too risky for a QA pass.
- There is a 'Supply Voltage' input (id=voltage), but the calculation never uses it.
- The calcType select calls updateCalcForm(), which is a stub that does nothing, so the 'mixed' option has no effect.
- At 390px width the page scrolls sideways (scrollWidth is 424). The cause is the shared nav tab bar from style.css/omni-utils, not this page.

## earthing.html

**Fixed**

- The horizontal strip electrode formula used rho/(pi*L), which gave twice the resistance. It is now rho/(2*pi*L)*ln(2L^2/(w*h)), as in BS 7430 / IEEE 80.
- The grid (Laurent-Niemann) formula used rho/(4*sqrt(A)) and under-estimated by a factor of sqrt(pi). It is now (rho/4)*sqrt(pi/A) + rho/L_total.
- Electrode inputs had no validation. Blank, zero or negative values for length, diameter, count, spacing, area or depth gave NaN or Infinity, and rod spacing of 0 divided by zero. Each input is now checked to be a positive number, with a warning toast if not.
- Target resistance had no validation (0 or a negative value gave a meaningless pass/fail). It must now be greater than 0.

**Open issues**

- The parallel-rod utilisation factor is an ad-hoc heuristic, not the BS 7430 / IEEE 80 lambda-factor method, so multi-rod results are only indicative.
- The plate formula rho/(4r) ignores burial depth: the plateDepth input is collected but never used.
- The suggested rod count (ceil(singleR/target*1.3)) is a rough rule and ignores mutual resistance.
- The Status cell uses hard-coded colours (#a5d6a7 / #ef9a9a), which may have low contrast on the light theme.

## emergencylighting.html

**Fixed**

- No input validation: a blank, zero or negative mounting height, lumens or width gave NaN, Infinity or 0.0 m spacing (and a divide-by-zero in the luminaire count). It now shows an inline 'Input error' message instead.
- The open-area name used '&sup2;' inside textContent, so the raw entity text showed in the method text. Replaced it with the ² character.

**Open issues**

- Classification mode uses rough luxFactor multipliers (1.25 for 0.5 lux, 0.35 for 10 lux) instead of the AS/NZS 2293.1 spacing tables for each lux level. This is an engineering approximation and should be replaced with real table data.
- The lumen method formula is heuristic: the reflectance is applied twice (to the effective lumens and to the UF). It is not an AS/NZS 2293 point-by-point method.
- Mounting height has no upper clamp: 100 m gives 25.9 m because the table value is clamped. There is no warning that the height is outside the table range (2.1 to 6 m).
- At 390 px the page scroll width is 400 px, a small horizontal overflow that probably comes from shared layout. Not changed.
- The 'Compliant' label is based only on spacing being between 6 and 25 m, which is misleading. It is not a code compliance check.

## essentialservices.html

**Fixed**

- Next-due dates were parsed as UTC (new Date('YYYY-MM-DD')) and written back via toISOString, so dates could shift by a day and statuses could be wrong depending on timezone; now parsed and formatted as local dates
- Month-end rollover: 31 Jan + Monthly gave 3 Mar; adding months now clamps to the last day of the month (gives 28 Feb)
- Changing Frequency did not recalculate Next Due; the frequency select now triggers a recalculation
- Prefilled values were put into value="..." without escaping, so a quote or < broke the row markup (and allowed injection); values are now escaped
- CSV export did not escape embedded double quotes, which corrupted columns; cells are now escaped with doubled quotes
- Category/status filters were not re-applied after a status changed; the filter now re-runs after updateStatuses
- The blank status placeholder was set with textContent as the literal text '&mdash;'; it now uses a real em dash

**Open issues**

- Row # numbering does not update when rows are deleted or filtered (entryCount is only decremented by deleteLast)
- Register data is not saved; a page reload loses everything
- Frequency options do not include Quarterly or 3-Monthly, which AS 1851 often requires; the sample NCC clause references (e.g. E1.4, E4.2) use NCC 2019 numbering, not the NCC 2022 E1D/E4D style
- showTab relies on the implicit global 'event'

## faultlevel.html

**Fixed**

- Supply validation accepted negative or blank X/R values and negative kVA, %Z or MVA, which gave meaningless fault levels (for example, tx X/R = -5 gave 15.4 kA instead of being rejected). It now requires kVA, %Z, V and MVA > 0 and X/R >= 0.
- A node label containing quotes or HTML broke the From Node dropdown and was injected unescaped into the results table. Options are now built with new Option() and the label is HTML-escaped in the summary.

**Open issues**

- The earth-fault loop uses the positive-sequence source impedance at the MSB and adds the CPC at the full length per phase run. When CPCs are run in parallel (Same as phase with 2-4 runs), the single-CPC assumption gives conservative results and is not stated on the page.
- The aluminium resistance factor of 1.64 is applied to every size, including small sizes that are not available in Al, and the reactance is not adjusted for PVC vs XLPE or for cable arrangement.
- There is no minimum earth-fault check against protective device disconnection (AS/NZS 3000 Table 8.1 / Zs max), and no voltage factor c (IEC 60909 cmax = 1.1) for maximum fault level.
- Duplicate node labels are allowed and silently overwrite each other in the impedance map.

## fireinterface.html

**Fixed**

- Export CSV threw a page error and downloaded nothing. It passed a table element to OmniExport.tableToCSV, which expects a selector string; that helper would also have dropped the trigger row-header cells. Export now builds headers and rows itself, trigger names included, and calls OmniExport.toCSV. Checked in Playwright: the download now fires.
- The 'Smoke Detector (Zone)' row did not match the general Fire Alarm row. Access control was N/A, passenger lifts were MON and the fire service lift was MON, but a smoke detector going off puts the panel into fire alarm, so mag locks should release and lifts should home. Changed to access TRIP, lifts TRIP and fire lift ON.
- The emergency generator was shown as starting (ON) for Fire Alarm, Sprinkler Flow and MCP. Generators normally start on mains failure, not on a fire alarm, so these are now MON. 'Mains Power Failure' still shows ON.

**Open issues**

- The 'Gas Suppression Trigger' row sets normal lighting and normal power OFF across the whole building. In practice only the protected room's supplies are isolated. This needs a project-specific judgement, so I left it as is.
- Export with every category filter unchecked: the matrix shows a warning box, and Export then shows a 'Generate matrix first' toast. That is acceptable, but the message is misleading.
- In OmniExport.tableToCSV (in shared omni-utils.js, which I did not edit), row-header <th> cells are ignored. Other pages that use it may export misaligned CSVs.

## gensizing.html

**Fixed**

- Negative kW was accepted and reduced the totals; it is now clamped to 0
- A PF above 1 or at or below 0 was accepted, which inflated or broke the kVA figures; it now falls back to 0.85
- A blank altitude, temperature, growth or fuel-runtime field gave NaN results; these fields now have defaults and are clamped
- At extreme temperature or altitude the derate factor could go to zero or below, giving an infinite or negative generator size; it now has a floor of 0.3
- The load table and step summary table overflowed at 390px width (page was 1053px wide); both are now wrapped in an overflow-x:auto container

**Open issues**

- The voltage dip estimate (start kVA / generator kVA) is very rough. It ignores the alternator's subtransient reactance Xd'' and the load already running, and the 20%/30% thresholds are rules of thumb
- The derating figures (3.5% per 1000 m, 2% per degree C above 40) are generic and not taken from manufacturer data
- The AS/NZS 3010 clause reference has not been checked
- The fuel figure assumes 0.27 L/kWh at 75% of design kW whatever the generator size or load; a reported value of 279 L may be wrong
- The step numbering in the first column does not renumber after a row is removed

## harmonics.html

**Fixed**

- Per-phase current basis was inconsistent: the fundamental used P/(230*1.732) and single-phase LED/IT harmonic currents used P/230 against 3-phase VSD currents, which distorted THD-I. Everything now uses a balanced per-phase basis of P/(3*230).
- The neutral multiplier used an arbitrary +0.3 fudge and a floor of 1, and ignored H9. It is now 3*sqrt(I3^2+I9^2) divided by the phase RMS current.
- The neutral result showed the literal text '&times;' because it was set with textContent. It now uses the × character.
- There was no input validation: blank, NaN or negative inputs, or a total load of zero, produced NaN/Infinity results. These now show a warning toast and stop.
- The spectrum table overflowed horizontally at 390px width. Its container now has overflow-x:auto.

**Open issues**

- THD-V is a fixed 15% of THD-I and the 'Supply Rating' input is never used. THD-V should come from source impedance (transformer kVA/%Z, or fault level) and the harmonic currents, which is a feature-level change.
- AS/NZS 61000.3.12 is an equipment emission standard, but it is applied to the whole installation at the PCC with a fixed Rsce>=33 table. A proper check would use the distributor's limits or IEEE 519 TDD at the PCC.
- Harmonic currents from different source types are added by RSS and phase diversity is ignored. The VSD spectrum also has no triplen cancellation modelled beyond its small table values.
- The load spectra are hard-coded generic values and the user cannot edit them.

## index.html

**Fixed**


**Open issues**

- Horizontal page scroll at 1280px desktop width (scrollWidth 1323): the .theme-toggle button that omni-utils.js injects sits past the right edge. The same thing happens on other pages (e.g. txsizing.html), so it comes from shared style.css/omni-utils.js and I could not fix it in index.html. At 390px there is no overflow.
- Minor: pressing Enter in search opens the first visible match using a CSS selector list on inline-style text ([style*=none]). It works today, but it would break if the display handling changes. It is low risk, so I left it.

## inspection.html

**Fixed**

- PDF and Word exports read obs.description/obs.photos, but observations store comment/photo, so every exported report left out all descriptions and photos. getReportData now maps comment to description and photo to photos.
- Pins were stored in absolute canvas pixels, so after zoom, fit-width or wheel zoom they drifted off their marked location. Pins now also store page-relative coordinates (xr/yr) and render scaled to the current canvas. Old saves fall back to x/y.
- Stored XSS/HTML breakage: the observation comment and assignee were injected raw into innerHTML and the Word export. They are now HTML-escaped.
- Loading a second PDF kept the old pageNum, which could exceed the new document's page count and fail to render. It now resets to page 1.
- The wheel-zoom targetZoom got out of sync with the +/-, Fit and Reset buttons, so the zoom level jumped on the next wheel scroll. It is now synced.
- Save/Load to localStorage threw uncaught exceptions when the quota was exceeded (photos as base64) or storage was blocked or corrupt. Both are now wrapped in try/catch with user messages.

**Open issues**

- PDF export calls addImage with format 'JPEG' for any photo data URL. PNG photos may fail and fall back to an error placeholder.
- No touch support for pan or pinch-zoom on mobile; panning is mouse-only.
- Observations cannot be edited or deleted individually. Only Clear All exists.
- The categories (plumbing, structural, HVAC) suit a generic building inspection, not an electrical one. There is no AS/NZS 3000 / 3017 reference field.
- Saved inspections are not tied to a specific PDF/drawing file, so loading them onto a different drawing puts pins in the wrong places.

## iprating.html

**Fixed**

- Public-access IK adjustment downgraded stricter environment ratings (e.g. Food processing IK09 + 'High' access returned IK08). It now only raises IK, never lowers it.
- The quick-reference table overflowed horizontally at 390px. It is now wrapped in an overflow-x:auto container.

**Open issues**

- At 390px the page still scrolls sideways (scrollWidth 665). The cause is the shared top nav tabs (a.tab / .has-dropdown) from shared style.css/omni-utils.js, which this task was not allowed to edit.
- The Equipment Type select (equipType) is read but never changes the recommendation. A GPO, luminaire, motor and cable tray all get the same IP/IK.
- Bathroom Zone 1 is listed as IP45 in the reference table, but AS/NZS 3000 requires IPX4 (IPX5 where water jets are used). It is conservative but not the code minimum. Data was left unchanged pending engineering review.
- The hazardous-area result shows 'IP65+'/'IK08+'. Those strings are not real ratings, and the CSV export can't be compared against them.

## lightingsearch.html

**Fixed**


**Open issues**

- With all 48 suppliers selected (the default), the query is about 1,280 characters with 48 'site:' OR terms. Google ignores everything after 32 words, so most suppliers are silently left out of the results. Fixing this needs a design choice: split the search into batches or tabs, or warn and cap the selection.
- Validation uses alert(); blank search and zero suppliers are handled. No console errors. No horizontal scroll at 390px. The page does no engineering calculations, so there was nothing to check against AS/NZS.

## loadschedule.html

**Fixed**

- Diversity was never applied: recalcAll read inputs[6] (the Category select) instead of inputs[5], so every row used 100%. Demand VA, current and overall diversity were all wrong. The sample now gives 72% instead of 100%.
- CSV export columns were shifted by one: Diversity % exported the category, Category exported the checkbox value 'on', and Essential was always 'No'. Fixed the indices.
- A diversity of 0% and a quantity of 0 were silently changed to 100% and 1 by the `|| default` pattern. Blank still falls back to the default, and values are now clamped (diversity 0-100, qty >= 0, VA >= 0, so negatives are blocked).
- Total current added 1P circuit currents to 3P line currents, which is not meaningful. It is now total demand VA / (sqrt3 x 400) for a 400V supply, or / 230 for a single-phase supply.
- Changing the Supply Voltage select did not recalculate; added onchange. Removed dead 3P logic that depended on supply voltage.
- CSV: double quotes in Circuit ID, Description and board name are now escaped, and the filename is sanitised with a fallback when the board name is blank.

**Open issues**

- 1P loads are not assigned to a phase (L1/L2/L3), so per-phase loading and imbalance cannot be shown. The total current assumes a balanced load.
- Each row is labelled VA, but no power factor or kW/kVA split is captured. Motor loads (lift, AHU) need PF and starting allowances.
- Diversity is a free per-row percentage rather than the AS/NZS 3000 Appendix C Table C2 method (e.g. GPO 1000W + 750W per point), so 'per AS/NZS 3000' in the intro overstates what the page does.
- The schedule is lost on reload: there is no save or load (except CSV export) and no CSV import.
- Category and Essential changes do not trigger a recalc. This is harmless today but would matter for any future category subtotals.

## loopimpedance.html

**Fixed**

- No input validation: a blank/negative Ze or a blank/zero/negative cable length gave NaN results or a false PASS. calculate() now stops and shows a warning toast.
- At 390px width the reference table pushed the page to 750px wide. The table is now in an overflow-x:auto wrapper, so the page stays at 390px.

**Open issues**

- The 45C temperature correction uses a flat 0.85 factor. The (234.5+45)/(234.5+75) ratio gives about 0.90, so Zs comes out slightly low (non-conservative).
- Cable impedance uses R only (no reactance). This is fine for small sizes but underestimates Zs for conductors of 35mm2 and larger.
- The supplyVoltage input has no effect, because Uo is always 230V. The 5s distribution-circuit limits for MCBs use the same magnetic multiplier as the 0.4s limits.
- The HRC and semi-enclosed fuse multipliers are rough approximations. The page already flags them as indicative only.
- The aluminium factor of 1.6 is a flat approximation.

## luxcalc.html

**Fixed**

- No input validation: blank/zero/negative dimensions, lumens, watts, MF or SHR produced NaN/Infinity results (divide by zero in room index, N, W/m2, efficacy, grid). Added guard with toast warning requiring positive values, MF<=1 and reflectances 0-1.

**Open issues**

- UF is a generic empirical approximation, not from a luminaire photometric UF table; comment formula disagrees with code.
- Room index uses full room height H rather than mounting height above working plane (Hm = H - working plane height, typically 0.7-0.85 m), overestimating k and UF slightly low-biased spacing; SHR spacing also uses H instead of Hm.
- Not browser-tested with Playwright in this pass (mobile 390px unchecked).

## luxlevels.html

**Fixed**

- Standard Reference badge always used the badge-1680 class; the badgeClass it computed (NCC vs 1680) was never used. It now applies the computed class.
- At 390px the table made the page scroll sideways (scrollWidth 654px). Under 700px the table now scrolls inside its own container, so the page no longer scrolls sideways.

**Open issues**

- Car park rows cite AS/NZS 1680.2.1 (the education standard). Car parks are covered by AS/NZS 1158.3.1 and AS/NZS 2890.1, so the references need checking against the standards.
- 'Kitchen (commercial)' is filed under the Circulation category, which looks like the wrong category.
- The intro mentions NCC Section J6, but no rows cite NCC, so the NCC badge is never shown.
- Several lux values (e.g. 200 lux for the server room, 300 for the control room) are not standard AS/NZS 1680 recommended maintained illuminance steps (40/80/160/240/320/400/600...) and need checking against the standard.
- No empty-state message is shown when the search matches nothing; only the count says 0.

## maxdemand.html

**Fixed**

- Negative, NaN and non-finite inputs were accepted and gave negative or invalid demand figures. All numeric inputs now go through a new num() helper that clamps them to 0 or more and floors point and unit counts to integers.
- In the C1 Multiple Dwellings tab, Approx. Power was per-phase current x 230 V, which is one phase only. It now multiplies by the selected number of phases, so a 3-phase supply shows total kW (balanced approximation).
- In the C3 tab, a power factor above 1, negative or blank now falls back to a value in (0, 1] (default 0.9).
- The print report put the project name, number, client, engineer, revision and notes into the HTML unescaped, so a '<' or '&' broke the report and allowed script injection. They are now HTML-escaped.
- Print report: when the browser blocked the pop-up, window.open returned null and the code threw a TypeError. It now shows a 'Pop-up blocked' alert instead.

**Open issues**

- At 390px width the page scrolls sideways (scrollWidth 459px). The cause is the shared top nav tabs in style.css / index nav, not this page, so it is out of scope here.
- C1 Multiple Dwellings: 1 unit per phase (e.g. 3 units on 3 phases) falls into Column 3, which covers 2-5 living units. This needs an engineering decision on whether to warn or handle it differently.
- Each C1 Multiple Dwellings result is one current for the heaviest phase. There is no per-phase breakdown when units are unevenly distributed.
- Main switch suggestion uses demand current only. It does not account for derating or the cable/protective device coordination checks in AS/NZS 3008.
- Not verified against the standard: the C3 VA/m2 values and the C1 Column 5 EV diversity factor (75%). They should be checked against the current edition of AS/NZS 3000 (2018 plus amendments).

## meterpanel.html

**Fixed**

- Unit count input: typing '1e9' parsed via parseInt to 1 instead of clamping to 500; now uses Number() and clamps to 1-500 in both syncUnits and computeLayout
- Unit count input: clearing the field instantly rewrote it to 1, so typing '25' after clearing produced '125'; blank input is now allowed while typing
- Common-area count had no upper bound (max=20 attribute not enforced); now clamped 0-100
- Working-zone overflow warning used a nonsense expression `${sp.sp ? '' : sp.name}`; simplified to sp.name

**Open issues**

- DNSP data uses identical 173x263 mm position sizes for 1ph and 3ph meters for every DNSP; 3ph CT/direct meters are normally larger, so the values need checking against the current Ausgrid ES1 / Endeavour MDI / Essential CEOP documents
- The DNSP figures (heights, IP ratings, rows) are hardcoded with no reference or revision date shown, so users can't trace or check them
- Height breakdown row 'Ground to bottom of lowest meter' uses minAGL while the structure height uses glandH; they are equal for all current data but would drift apart if the data changes
- Phase radios are hidden inputs (display:none), so they can't be reached with the keyboard

## nswirviewer.html

**Fixed**

- Pressing Escape in the page-number box for a clause still saved the typed value, because the blur handler ran save() after cancel. Added a done guard so Escape now cancels and Enter followed by blur saves only once (no second toast).
- Mobile at 390px: the sidebar stayed a fixed 300px, which left the PDF pane only 90px wide. Added a media query at 700px and below that stacks the sidebar (38vh) above a full-width PDF.
- Clicking Go with a blank, zero or negative page number did nothing and gave no message. It now shows the toast 'Enter a valid page number'.

**Open issues**

- The sidebar label says the document is the November 2018 edition. Check that this is still the current NSW Service and Installation Rules edition.
- Page numbers past the end of the PDF (e.g. 99999) are accepted without a check, because the total page count is not known.
- The PDF in an iframe depends on the browser's built-in viewer. Many mobile browsers (iOS Safari, Android Chrome) will not display it inline.

## pfcsizing.html

**Fixed**

- No input validation: PF > 1 or <= 0 gave NaN results, target PF <= existing PF gave negative kVAr and NaN resonance order, zero/blank load or transformer values gave Infinity/NaN. Now blocked with toast warnings.
- Line current reduction was hard-coded to 400 V regardless of the selected supply voltage (wrong for 415 V/690 V/11 kV); it now uses the selected V L-L.
- The suggested stepped configuration used Math.round, which could give a total below the required kVAr (under-correction); changed to Math.ceil so the installed kVAr is at least the requirement.
- When resonance is near the 3rd harmonic, the page recommended 7% detuning (189 Hz, about the 3.8th order), which does not protect against the 3rd. It now recommends 14% (134 Hz).

**Open issues**

- At 390px the page scrolls sideways by about 20px. The cause is the shared top-tabs nav (style.css/omni-utils.js), not this page.
- The resonance check uses only transformer short-circuit kVA. It ignores upstream network fault level and the existing load damping, and treats Ssc/Qc as using the full bank, not the per-step kVAr.
- The CSV export reads values from the DOM, so after an invalid input it can export results from the previous calculation.
- Frequency is read-only, and the 'Low harmonics' option has no effect on the detuning decision.

## pvsizing.html

**Fixed**

- No input validation: blank, zero or negative values (usage, efficiency=0, offset=0) gave NaN or Infinity results and broke the chart. Now checks the inputs and shows a warning toast.
- The monthly chart total did not match the annual yield: raw multipliers times days summed to about 0.4-1% off 365 x daily. The monthly profile is now scaled so the 12 months add up to yearlyGen.
- The export guard only checked for an em dash, but the initial systemSize is an empty string, so Export before Calculate produced an empty CSV. It now also checks for empty text.

**Open issues**

- The location lookup maps peak-sun-hour values to city names, so any two sites with the same PSH would collide. Rural (4.5) and High Sun (6.5) silently use the Sydney profile.
- The chart canvas has hard-coded colours (#333/#666) that are unreadable in dark mode. At 390px the canvas scales down via CSS, so labels are very small.
- PSH values are single annual averages and do not account for tilt, azimuth or shading. Efficiency is one lumped derate, not an AS/NZS 4509/5033 style derate (temperature, soiling, cable, inverter).
- Financials use a flat 365-day year and ignore panel degradation and inverter clipping.

## qa.html

**Fixed**

- Busbar short-circuit withstand formula said k = 13 (Cu) / 8.5 (Al) with I in kA. busbarsizing.html actually uses the adiabatic k = 143 / 94 A·s^0.5/mm². Changed the formula to I_cw = k × A / (1000 × √t) kA with k = 143 / 94.
- CT accuracy-class heading cited the superseded AS 60044-1. It now cites AS 61869.2, which matches the standards list in the same section.

**Open issues**

- Loop impedance (section 12) gives MCB magnetic multipliers B=5, C=10, D=20 × In. AS/NZS 3000 Table 8.1 Zs limits use Type C = 7.5 × In and Type D = 12.5 × In, so the limits shown for C and D are too strict. The calculator page loopimpedance.html uses the same values, so the fix has to be made in both places together. The doc was left as-is so it still matches the tool.
- RCD section calls Type AC/A/B 'Type I/II/III'. Under AS/NZS 3190, Type I and Type II are sensitivity classes (≤10 mA and >10 mA), not waveform types. rcdselect.html uses the same labels, so it was left unchanged here.
- Smoke control: 'FW3/FW4' are not AS/NZS 3013 classifications. AS/NZS 3013 uses WS classifications (e.g. WS52W). Needs domain review.
- At 390px the page's scroll width is 627px. The cause is the shared top-tabs nav (dropdown and theme-toggle positioning when the Verification tab is active), which comes from style.css and omni-utils.js. The page's own content does not overflow.
- Sections are typed by hand and can drift out of step with the calculators (the busbar k value was one case). There is no automated check that they agree.

## rcdselect.html

**Fixed**

- Socket-outlet threshold used 20 A; AS/NZS 3000:2018 cl 2.6.3.2 applies 30 mA RCD to socket outlets up to 32 A. Fixed in the logic, notes, selection guidance and quick-reference table (also the VSD rating check).
- At 390px the page scrolled sideways (scrollWidth 522) because of the quick-reference table. Wrapped the table in an overflow-x:auto container.
- The Reference field showed a doubled standard name such as 'AS/NZS 3000 AS/NZS 3003 cl. 5.2' for the medical and solar cases. It now adds the AS/NZS 3000 prefix only when the clause does not already name a standard.
- The fire/essential and wet-area clause links pointed to #cl-2.6.3 while their text said 2.6.3.5 and 2.6.3.4. The anchors now match the text.

**Open issues**

- RCD type naming mixes up two systems. In AS/NZS 3190, Type I/II refer to sensitivity (10 mA / 30 mA), while AC/A/B (IEC 60755/62423) refer to waveform. Labels like 'Type II (A)' and 'Type III (B)' and the info box are misleading and need a terminology rewrite.
- Residential circuits are not fully covered: 2018 cl 2.6.3.2.2 requires an RCD on every final subcircuit in a domestic installation, but the default switch branch leaves required=true without a specific note. There is also no check of the cl 2.6.3.2.2 requirement to spread circuits over at least 2 RCDs or 3 lighting circuits.
- Commercial lighting is shown as only 'recommended'. Check this against the 2018 non-residential clause (2.6.3.2.3) and any later amendments.
- Aircon uses 'if (true)', so the VSD Type B advice shows on every A/C, residential included. This is harmless but should be a separate 'inverter' input.
- The fire/essential exemption gives a contradictory 'NOT REQUIRED' result when a wet or outdoor location forces required=true and 30 mA. The override cancels the exemption without any note.
- The carpark and industrial locations have no specific rules.

## sld.html

**Fixed**

- Power factor outside 0.5-1 (e.g. 5 or -1) was used as-is, giving nonsensical currents and breaker sizes; now it is clamped to fall back to 0.9 when out of range or blank
- The default Fire Pump example circuit used RCD protection. That contradicts AS/NZS 3000 cl 7.2, which says fire and smoke control equipment must not be protected by RCDs (nuisance tripping would stop the pump). It now defaults to MCCB.

**Open issues**

- Motor breakers are sized with a flat 1.5x FLC rule. It does not consider motor starting method (DOL or VSD) or AS/NZS 3000 / manufacturer coordination tables.
- Nothing checks that outgoing ways do not exceed the main or essential section rating, and no diversity is applied.
- The page accepts any protection type for essential or life-safety circuits and never warns about it.
- loadConfig does not refresh the floor selects before it adds rows, so saved floors still work, but stale state is possible if the floors string is edited before loading.

## smokecontrol.html

**Fixed**

- No input validation: blank/zero/negative fan qty or kW produced NaN/0 results; now shows a warning toast and hides results
- Exhaust summary printed unformatted floating-point total kW (e.g. 0.30000000000000004); now toFixed(1)

**Open issues**

- Fixed assumptions (pf 0.85, eff 0.9, 415 V) are not user-editable and are not shown
- The cableRating variable is computed but never used
- Total running current leaves out the damper actuator load
- Starting kVA uses only the start current, with no start power factor

## spdsizing.html

**Fixed**

- Thunderstorm days had no validation: blank, negative or 0 gave NaN or an invalid value and still produced a confident risk result. It now uses parseFloat, accepts only 0-300, and shows a warning toast for anything else.
- The SPD selection reference table overflowed the 390px mobile viewport (503px wide, causing a horizontal page scroll). It is now wrapped in an overflow-x:auto container.
- The Type 2 zone card always said 'Install at sub-DBs', even when Type 1 was not required. In that case the MSB had no SPD. It now says 'Install at MSB and sub-DBs' when there is no Type 1.

**Open issues**

- Inconsistent Type 1 Iimp: the VERY HIGH recommendation says >=25 kA per pole, but the zone card and reference table say >=12.5 kA. Neither is tied to an LPL class (IEC 62305 / AS/NZS 1768).
- The risk score is an ad-hoc point scheme labelled as an 'AS/NZS 1768 Annex' assessment. It is not the standard's R1/RT risk method, and the cited clause 'cl. 4.3' is not verified.
- Type 3 is specified by Imax >=10 kA (8/20). Type 3 / Class III is actually tested with a combination wave (Uoc), so this is technically wrong.
- The CSV export dumps the first 500 characters of innerText into a single cell instead of structured rows.
- Thunder days (Td) are used instead of ground flash density Ng, which AS/NZS 1768 uses (Ng ~ 0.01*Td^1.4 for Australia, or the maps).
- Header/nav tabs extend beyond 390px. This comes from the shared style/nav, not this page.

## switchboard.html

**Fixed**

- Mobile layout: at 390px width the drawing canvas grew to its SVG's width (516px) and caused horizontal page scroll. The stacked layout used align-items:flex-start. It now stretches with width 100% and a 16px gutter, so the canvas scrolls inside itself.
- Module count inputs were not clamped. A huge value (9999) packed thousands of cubicles, about 320k SVG elements, and hung the page; negative values were also accepted. val() now clamps each count to between 0 and the input's max attribute.

**Open issues**

- Shared top nav tabs extend past 390px. This comes from style.css or the shared nav, which this task does not allow editing.
- Values outside the allowed range are silently clamped while the input still shows what was typed. There is no visible validation message.
- Not verified: the engineering figures are documented in the code with sources (Form presets, the Hager/NHP heights, the NSW Metering Annexure CT spacing). Some are marked 'judgement' in the code (630/800 A Form 3bih, the Form 4a +100 mm).

## switchroom.html

**Fixed**

- Mobile (390px): .sr-canvas-wrap overflowed its column (33-407px), causing horizontal page scroll; constrained to 100% width in the <=960px media query
- Add Equipment accepted out-of-range width/depth (e.g. 99999 mm wide giving an 11 m+ room); now clamped to the inputs' max (10000 / 2000 mm)
- Inline table edits of width/depth were not clamped to max, and the table kept showing invalid typed values (e.g. -50) while the model held 100; now clamped and the list re-renders
- Import JSON with a non-array 'equipment' field crashed later in rendering; now rejected with the 'invalid JSON file' toast

**Open issues**

- Residual ~32px horizontal overflow at 390px comes from the shared theme-toggle/nav in style.css/omni-utils.js (not editable here)
- Clearance model is simplified: it uses a fixed 600 mm side gap and 1000/1400 mm front clearance and doesn't check the AS/NZS 3000 Cl 2.10.2.4 requirement of 600 mm egress past fully open board doors or the escape-route distance to an exit
- Saving to a cookie may silently fail for large layouts (4 KB cookie limit)

## tcommissioning.html

**Fixed**

- Electrical Testing progress text showed '0 / 12 complete' at load but there are only 11 items (corrected to 11)
- Voltage tolerance stated as +/-6% (216-244V); corrected to AS 60038 230V +10%/-6% (216-253V) in the checklist item and the reference table
- Tab bar of 5 buttons overflowed at 390px mobile width; added flex-wrap to .tabs
- Export CSV button was not hidden in print media; added .btn-export to print hide rule

**Open issues**

- Clause numbers for tests (8.3.2.1-8.3.2.7) do not match AS/NZS 3000:2018 Section 8 numbering (e.g. continuity 8.3.5, IR 8.3.6, polarity 8.3.7, EFLI 8.3.9, RCD 8.3.10); depends on as3000viewer anchors, so left as is
- Earth electrode <=10 ohm presented as a criterion; AS/NZS 3000 has no fixed electrode resistance limit (industry rule of thumb only)
- Generator item says 415V; Australian nominal is 400V
- Checkbox state is not persisted; refreshing loses all progress
- showTab relies on the global window.event (deprecated); works in Chromium but fragile
- Export CSV only available on the Pre-Energisation tab although it exports all groups

## txsizing.html

**Fixed**

- Added input validation: a blank, zero or negative load, a diversity factor or PF outside 0–1, a negative growth allowance, an invalid ambient temperature or a negative impedance now shows a toast. Before this the page printed NaN results.
- At 390px width the reference table overflowed (scrollWidth 536px). It is now wrapped in an overflow-x:auto container, so the page no longer scrolls sideways.
- The 'Suitable selection' message claimed loading was in the 60–80% range, but it is shown for any loading between 40% and 85%. The text now gives the real band.

**Open issues**

- The fault level uses an infinite-source approximation (FLC/Zk) and ignores the upstream HV network fault level, so it overstates the fault current. It is conservative for equipment ratings but not for protection.
- The 'Dry type (AF)' option gets no forced-air uplift in rating. It is treated exactly like AN.
- Above 2500 kVA, an overloaded result recommends '(parallel TX kVA)', which reads awkwardly. The page also never suggests how many transformers to run in parallel.
- The reference table always uses dry-type losses and 433 V FLC, whatever type and secondary voltage are selected.
- estLosses has an unused variable 'f'. Its loss values are rough heuristics, not AS 60076 / MEPS tables.
- The primary voltage input is collected but never used: there is no primary FLC or HV fuse sizing.

## upssizing.html

**Fixed**

- VRLA temperature correction was inverted: it added capacity below 25 degC and removed it above. It now derates capacity below 25 degC by about 0.8% per degC (IEEE 485 style, floor 0.7) and takes no credit above 25 degC.
- There was no input validation, so a blank load, PF = 0, ageing factor = 0 or recharge time = 0 produced NaN/Infinity results. The calculation is now blocked and a warning toast is shown for invalid inputs.

**Open issues**

- N+1 sizing treats each module as the full design kVA (in effect 1+1). True N+1 with N > 1 modules (e.g. 3x40 kVA for 80 kVA) is not modelled.
- DC bus voltage (480 V), inverter efficiency (0.94) and the 100 Ah block size are hard-coded. The 'strings' figure is really a count of 100 Ah parallel strings and can mislead users.
- No temperature correction is applied for Li-ion or NiCd. The energy densities used for the weight estimate are rough.
- The note cites AS/NZS 3000 Cl 5.4 for battery-room ventilation. The more relevant references are AS 2676 / AS/NZS 4029 and AS 3011 (lead-acid battery installations).

