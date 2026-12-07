# Phase 1 BIM Development and Review

**Project:** Six-storey mixed-use commercial building  
**Location assumption:** Kabacan, Cotabato, Philippines  
**Model status:** Phase 1 draft for owner review; schematic academic model

## Model development

The starter IFC4 geometry was retained and extended above its existing two levels. The inspected slab footprint is approximately **49.0 m by 22.9 m**. The existing storeys sit at world elevations 0 m and 3 m. Four new storeys were added at 6 m, 9 m, 12 m, and 15 m; the flat roof is at 18 m.

| Level | Proposed use |
|---|---|
| Ground | Existing template layout retained |
| First | Existing template layout retained |
| Third | Office suites and shared meeting rooms |
| Fourth | Professional offices and business suites |
| Fifth | Co-working, training, and meeting facilities |
| Sixth | Multipurpose amenity and tenant support |
| Roof | Screened service zone, mechanical equipment, roof access, and rainwater downpipes |

The four new storeys include partitioned planning zones, glazed elevations, doors, floor slab panels, two stair cores, a lift shaft, and roof service provisions. Schematic columns and beams follow a regular, vertically repeated grid. Basic electrical, plumbing, and mechanical elements are represented on the new floors.

## Verification results

- **Six occupied storeys:** confirmed at elevations 0, 3, 6, 9, 12, and 15 m.
- **Original model preserved:** all 126 original geometric products were compared before and after export; no geometry changes or missing products were found.
- **IFC schema validation:** IFC4; zero schema validation issues reported by IfcOpenShell.
- **MEP and structure coordination screen:** no overlaps greater than 20 mm found by the axis-aligned bounding-box screen. This is a preliminary screen, not a full geometric or code review.
- **Model content added:** 128 schematic columns, 208 schematic beams, 8 stair flights, 112 windows, 52 doors, 28 lighting fixtures, 4 distribution boards, 4 duct segments, 16 air terminals, 12 pipe segments, and 12 sanitary terminals. Other additions include 20 space zones, lift and roof equipment, slab panels, and parapets.

## Design assumptions and limitations

- The upper-floor grid is a modeling proposal because the starter file does not define a structural grid or structural system.
- Column and beam geometry is illustrative only (300 mm square columns and 360 x 450 mm beams). The 100 mm new floor slab thickness follows the starter slab representation. These dimensions do not represent verified design sizes, loads, reinforcement, capacity, or construction details.
- Stairs, lift, openings, fire protection, occupant loads, accessibility, travel distances, and egress have not been checked against the National Building Code or other applicable standards.
- MEP routes and equipment are schematic. No equipment capacities, duct or pipe sizing, hydraulic calculations, slopes, electrical loads, or service connections have been designed.
- The original two floors contain no explicitly classified stair, lift, door, or slab-opening objects. Their geometry was preserved as requested. As a result, the new stair/lift core has no verified connection through the existing floors to ground level. This prevents claiming a complete, code-ready vertical circulation system.
- A native Blender/Bonsai project file is not included. The IFC4 model is the editable BIM deliverable; Bonsai could not initialize in the headless authoring session because of a permission error.

## Review decision needed

Please review the model and choose how to handle vertical access before Phase 2:

1. **Keep the original first two floors unchanged.** Accept the lower-floor stair/lift connection as an unresolved schematic limitation and proceed to the construction schedule.
2. **Revise the original floors.** Approve targeted stair/lift openings and connections through the existing levels, then review the revised Phase 1 model before continuing.

No construction schedule, BOQ, costing, or technical write-up has been started.
