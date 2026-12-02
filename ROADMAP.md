# switchboard-tools roadmap

Priorities: P1 = high value, small to medium effort. P2 = high value with large effort, or medium value. P3 = nice to have.

## Cable and protection
- **cablesizing.html**: P1 Short-circuit I²t withstand (**IN PROGRESS**); P1 Ib≤In≤Iz coordination + earth size; P1 Fault-loop Zs check; P1 Parallel cables and sizes to 630 mm²; P2 mV/A·m VD with reactance; P3 Multi-circuit schedule
- **cableschedule.html**: P1 Save/load + CSV import (**IN PROGRESS**); P1 Auto earth + VD; P2 Ib/In/Iz columns; P2 Take-off totals; P2 Per-row actions; P3 Title block
- **loopimpedance.html**: P1 Measured vs calculated Zs (**IN PROGRESS**); P1 Reactance and parallel conductors; P2 Multi-circuit schedule; P2 Ze builder; P3 Manufacturer curve library
- **faultlevel.html**: P1 IEC 60909 c factor min/max (**IN PROGRESS**); P1 Disconnection check; P1 Cable k²S² withstand; P2 Peak rating check; P2 Motor/generator contribution; P3 Save + tree view
- **discrimination.html**: P1 MCCB STD/ZSI inputs; P2 TCC overlay plot; P2 Fuse I²t check; P2 Multi-level cascade; P2 Manufacturer tables; P3 Report export
- **rcdselect.html**: P1 VSD/DC leakage toggle (**IN PROGRESS**); P1 Multi-circuit RCD allocation planner; P2 Test record generator; P2 Upstream discrimination; P3 Terminology/edition selector
- **conduit.html**: P1 Conduit class selector; P1 Custom cable OD; P2 Spare capacity target; P2 Multi-run schedule; P3 Bend/pull checks; P3 Cross-section SVG
- **cabletraysizing.html**: P1 Tray/tier-aware derating; P2 Span/load check; P2 Segregation; P3 SVG cross-section; P3 CSV import; P3 OD library
- **cableweight.html**: P2 Multi-cable tray loading; P2 Drum selection; P2 Pulling tension; P3 OD variants; P3 Scrap value; P3 Riser load
- **busbarsizing.html**: P1 Electrodynamic force/support spacing; P2 Enclosure derating; P2 Al/custom tables; P2 N/PE sizing; P3 VD/loss; P3 Print sheet

## Demand and loads
- **loadschedule.html**: P1 Phase allocation/imbalance (**IN PROGRESS**); P1 Save/load + CSV; P1 Essential subtotals; P2 PF/kW/kVAR; P2 Spare capacity; P2 Appendix C mode
- **maxdemand.html**: P1 Save/load JSON; P1 Itemised C2 entry; P2 Per-phase balancing; P2 Link to cable sizing; P3 Itemised print; P3 PV/EV notes
- **diversity.html**: P1 Phase/kVA output; P2 Per-group C1 calculator; P2 Mixed building; P3 EV allowance; P3 Report
- **sld.html**: P2 MD per section; P2 Fault kA annotation; P2 Cable per way; P2 Life-safety warnings; P3 Title block; P3 CSV import/export

## Plant sizing
- **txsizing.html**: P1 HV source fault level; P2 LV cable/main switch; P2 HV protection; P3 Tap/regulation; P3 MEPS losses; P3 Load schedule input
- **gensizing.html**: P1 Xd'' voltage dip; P2 Harmonic oversizing; P3 Fuel curves; P3 Step optimiser; P3 Save/report
- **upssizing.html**: P1 N+X modular; P2 DC bus/battery data; P2 Input cable/protection; P3 Generator check; P3 Ventilation; P3 Constant-power table method
- **pfcsizing.html**: P1 Tariff payback; P1 Detuned capacitor voltage; P2 Resonance vs step chart; P3 Feeder sizing; P3 Interval import
- **harmonics.html**: P1 PFC resonance check; P1 Source-impedance THD-V; P2 Neutral derating; P3 K-factor; P3 Custom spectra; P3 Active filter
- **pvsizing.html**: P1 AS/NZS 5033 string sizing; P1 Itemised derates; P2 Tilt/export limit; P3 Cable VD; P3 NPV; P3 Battery
- **ctsizing.html**: P1 1 A vs 5 A comparison; P1 Protection ALF/knee-point; P2 Temperature-corrected burden; P3 DNSP presets; P3 Multi-CT export
- **spdsizing.html**: P1 Lead length / effective Up; P2 Earthing-aware Uc; P2 Backup fuse; P3 Risk calc; P3 PV DC; P3 Export
- **earthing.html**: P1 Multi-rod lambda method; P1 Touch voltage/EPR; P2 Rod + grid; P2 Conductor sizing; P3 Wenner interpreter; P3 Seasonal/report

## Lighting and life safety
- **lightingsearch.html**: P1 Batched search + datasheet toggle (**IN PROGRESS**); P2 Spec chips; P3 Presets; P3 Category shortcuts; P3 Supplier filter
- **luxcalc.html**: P1 Working plane/mounting height; P2 AS/NZS 1680 presets; P2 NCC J6 check; P3 Layout diagram; P3 UF import
- **luxlevels.html**: P2 Lumen-method count; P2 NCC J6 lookup; P2 Schedule builder; P3 2293 cross-reference; P3 Full parameters
- **emergencylighting.html**: P1 Exit sign viewing distance; P2 Real 2293.1 spacing tables; P2 Layout count; P3 Battery duration; P3 Test log
- **fireinterface.html**: P1 Editable C&E cells; P2 Commissioning sheet; P2 Clause notes; P3 NCC presets; P3 Zones
- **smokecontrol.html**: P1 Editable motor data; P2 Generator sequencing; P2 Fire-rated cables; P3 C&E; P3 Protection guidance
- **essentialservices.html**: P1 Save/import register; P2 AS 1851 templates; P2 Annual report; P3 .ics export; P3 History; P3 Multi-building
- **iprating.html**: P1 Rating compliance check; P2 Equipment adjustments; P3 NEMA/IK cross-reference; P3 Schedule; P3 Zone wizard

## Boards and rooms
- **switchboard.html**: P1 Fault/IP data panel; P2 Feeder CSV; P2 DXF/PDF export; P3 Named saves/link; P3 Heat/weight; P3 Side view
- **switchroom.html**: P2 Door-swing egress check; P2 Dimensioned export; P3 Heat load; P3 Arc-flash overlay; P3 Cable zones; P3 DNSP rules
- **meterpanel.html**: P1 DNSP clause citation; P2 Custom labels/CSV; P2 Elevation export; P3 MD link; P3 Mixed metering

## Documentation and site tools
- **tcommissioning.html**: P1 Persist progress (**IN PROGRESS**); P1 N/A/defect status; P2 Printable report; P2 Test results sheet; P3 Additional checklists
- **inspection.html**: P1 Edit/delete observations; P1 JSON project save; P2 Electrical categories/clauses; P2 Report snapshot; P3 Touch/camera; P3 Test results
- **designcert.html**: P1 Save/load; P1 Revision register; P2 Pull values from other calculators; P3 State templates; P3 Departures; P3 Signature/logo
- **as3000tips.html**: P1 Deep links; P1 Source badges; P2 Mini-calculators; P3 Checklist export; P3 Variation flags
- **as3000viewer.html**: P1 Clause jump box; P1 Citation links; P2 Full-text search; P2 Calculator cross-links; P3 Bookmarks; P3 Amendments
- **nswirviewer.html**: P1 Deep links/copy reference; P2 Full-text search; P3 Cross-references; P3 Bookmarks; P3 Calibration export
- **qa.html**: P1 Assumptions callouts; P2 Worked examples; P2 Constants consistency; P3 Edition log; P3 Search; P3 PDF
- **index.html**: P1 Keyword/synonym search; P2 Favourite toggle; P2 Workflow paths; P3 Edition badges; P3 Project context
