<!-- This skills bundle has been generated using 'A-Skills' (https://github.com/a-mcorp/a-skills). -->
# 3D Printing Conventions

- Prefer a single feature that serves several functions over separate features.
- Give function precedence over appearance. Within that constraint, follow the project's artistic direction, with chamfered edges and rounded forms on visible surfaces.
- Prioritise ergonomics where possible: place controls, weight and indicators according to how the device is held and used.
- Design parts to print without supports: start every overhang from an already printed surface - the bed or a wall - from its first layer, at 45 degrees or steeper, and use gussets and pointed openings instead of flat bridges and floating features.
- Cut openings perpendicular to the wall, unless the axis of the part behind them sets their direction. Give internal openings a pointed (V-shaped) arch, and narrow openings visible from the outside a teardrop profile: a rounded end, with a 45-degree point at the end printed last. Keep large round openings round, with a small peak for the sag of their top.
- Reinforce a weak part (overlaps at joints, fillets, thicker walls) rather than reshape it.
- Include the mounts for optional parts from the start, so the parts can be added later without a reprint.
- Check enclosure designs against the following:
  - batteries: free space on every side and above for swelling with age, no sharp features facing the cell, and an insulating wrap (e.g. Kapton tape);
  - PCB edges: at least 0.3 mm of clearance, and 1–2 mm around hand-soldered pins and parts;
  - components under a printed part: a margin for print tolerance above the tallest one, not only its measured height;
  - speakers: space for the cone and its travel in front of the frame;
  - buttons: distinguishable by function (shape, colour or placement), with disruptive actions, such as power, harder to trigger by accident than the main control;
  - screws: clear of batteries and PCBs; a head facing either is round (pan) or flush with its thread.
- Treat a 3D-printed part as accurate to 0.1 mm at best, from a well-calibrated printer. Do not design clearances, offsets or corrections finer than that.
- Before designing a part, ask the Operator for its material and for the clearance-hole series, chosen by how accurately the screwed parts must line up; use the medium series when none is given.
- Size the holes that screws pass through exactly from the clearance-hole standard (ISO 273), in the chosen series, kept as a design parameter.
- Size nut pockets from the nut standard's largest width across flats and height (ISO 4032), widened by a hole class from the tolerance standard (ISO 286): coarse (H14) by default, unless the Operator asks for a tighter class, with the depth following the same class. Draw each at its class's upper limit, rounded down to the printer's accuracy so it stays inside the class.
- Size pilot holes, into which screws cut their own thread, from one thread engagement parameter: 40 % for printed plastic, unless the Operator specifies otherwise. Name the source of every other screw hole's size, such as holes for inserts.
- Round pilot hole sizes calculated from the thread engagement to the nearest step of the printer's accuracy; leave clearance holes at the standard's values.
- Give every part a hole offset parameter, zero by default: a constant added to the diameter of every round hole (screw, pin and insert holes, counterbores and countersinks) after all other calculations. Set it only when the material's shrinkage or the printer keeps round holes from coming out accurately.
- Mark printed models on the inside with a maker's mark naming the maker and the model. Confirm the names with the Maintainer, and never remove an existing mark.
