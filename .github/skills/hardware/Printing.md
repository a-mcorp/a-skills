<!-- This skills bundle has been generated using 'A-Skills' (https://github.com/a-mcorp/a-skills). -->
# 3D Printing Conventions

- Prefer a single feature that serves several functions over separate features.
- Give function precedence over appearance. Within that constraint, follow the project's artistic direction, with chamfered edges and rounded forms on visible surfaces.
- Prioritise ergonomics where possible: place controls, weight and indicators according to how the device is held and used.
- Design parts to print without supports: every overhang starts from an already printed surface and is steep enough to carry itself.
- Shape openings to print accurately in their orientation, so that sagging and distortion do not affect their function.
- Reinforce a weak part (overlaps at joints, fillets, thicker walls) rather than reshape it.
- Include the mounts for optional parts from the start, so the parts can be added later without a reprint.
- Leave clearance around every component for the print's tolerance, for the component's own movement or expansion, and for its protruding parts.
- Protect the internal components: keep sharp edges and fasteners clear of batteries and circuit boards, and insulate where contact is possible.
- Make controls distinguishable, and disruptive actions harder to trigger by accident than the main ones.
- Treat a 3D-printed part as accurate to 0.1 mm at best, from a well-calibrated printer. Do not design clearances, offsets or corrections finer than that.
- Before designing a part, ask the Operator for its material and for the clearance-hole series, which sets how accurately the screwed parts line up; use the medium series when none is given.
- Size the holes that screws pass through from ISO 273, in the chosen series.
- Size nut pockets from the nut's dimensions in ISO 4032, widened by a tolerance class from ISO 286.
- Size pilot holes from the screw's diameter and pitch, with one thread engagement parameter for the whole design. Take the holes for inserts from their maker's data.
- Round calculated sizes to the printer's accuracy, and keep the standards' values as published.
- Give round holes one adjustable offset, zero by default, for materials or printers that do not reproduce them accurately.
- Mark printed models on the inside with a maker's mark naming the maker and the model. Confirm the names with the Maintainer, and never remove an existing mark.
