# BigBig Office — Heat Pump Retrofit

Load analysis and equipment selection for a heat pump retrofit of a 1,113 sf
commercial tenant suite in the Bronx, NY (ASHRAE Climate Zone 4A). Independent
portfolio project.

## The building

Suite 201, second floor of a three-story mixed-use building, four enclosed
rooms, no existing ductwork. The suite sits directly above a ground-floor auto
repair shop, which turns the floor slab into a thermal boundary between two
differently conditioned spaces — an unusual load component and the reason a
hand calculation was needed alongside the software.

## Results

| | |
|---|---|
| Design cooling load | 52,104 BTU/h (4.34 tons) |
| Design heating load | 38,281 BTU/h |
| Load density | 46.8 BTU/h·SF cooling (typical office: 30–40) |
| Selected equipment | Mitsubishi MXZ-SM60NLHZ ductless multi-split |
| Cooling capacity at design | 60,000 BTU/h, 115.2% of load |
| Balance point | −6.8°F, ~24°F below design; no supplemental heat required |

Two components drive the load: northwest glazing at 35% of cooling, peaking at
4 PM in July, and the floor over the shop at 29% of heating and 21% of cooling.

## Method

Heat balance calculation via EnergyPlus in Revit Systems Analysis for envelope,
solar, and internal gains. The floor partition was hand-calculated in Excel,
since Revit generated no analytical surface for it. Software output was then
corrected component by component to the design temperatures required by the
NYS Clean Heat program, which Revit would not accept as a weather override.

Methodology anchored on ASHRAE Standard 183 and Fundamentals rather than
Manual J, which its own guidance prohibits for commercial applications.
Equipment sized under Con Edison Program Manual §3.2.1 and Appendix 1, using
maximum capacity at design temperature interpolated from NEEP certificate
points.

## Contents

| File | |
|---|---|
| `BigBig Office HVAC Load-Selection Report.pdf` | Full report — method, results, selection, limitations |
| `Load Calculation Workbook.pdf` | Floor U-value derivation, design temperature correction, equipment screening |
| `Revit Load Report.pdf` | Raw Systems Analysis output, before correction |
| `Mitsubishi NEEP Certificate.pdf` | Capacity data for the selected unit |

## v1 → v2

Version 1 was finished and posted for review on r/MEPEngineering and
r/buildingscience. The review found real errors and the project was reopened.
Both versions are included.

What changed:

- **Method statement was wrong.** The report claimed ASHRAE RTS; Revit Systems
  Analysis runs EnergyPlus, a full heat balance method.
- **Internal gains were credited against the heating load.** The software
  subtracted full peak lighting, plug, and occupancy load — 10,699 BTU/h, about
  28% of the corrected heating load — at a design hour when the space is
  unoccupied.
- **The floor carried one U-value in both directions.** Still-air film
  resistance depends on whether heat flows up or down, so the assembly needs two:
  0.375 winter, 0.488 summer.
- **The adjacent shop was treated at outdoor temperature.** That is circular,
  since the floor loss is a heat input to that space. Replaced with a chain from
  ASHRAE 90.1 setback requirements and Manual J8 Table 4C.
- **Design conditions were the software's, not the program's.** Corrected to
  87.9 / 72.3 / 17.3 °F per the NYS Clean Heat lookup.
- **The v1 conclusion was wrong.** It concluded no compliant equipment existed.
  That rested on an understanding of the Con Edison sizing requirements formed
  without reading the program manual. The percentages are not caps — they
  trigger a written justification, and only the one tied to the dominant load
  applies. Reading the document reversed the finding.

## Open items

Sensible capacity verification against manufacturer data, indoor head selection
and connected capacity ratio, and a dedicated ERV or DOAS for the ~127 CFM
outdoor air requirement, which a ductless system cannot deliver. All are
documented in the report as design-development scope.
