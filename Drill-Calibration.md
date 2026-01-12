As we usually use 0.6mm drill bit, even a small misalignments between centres of laser and engraver heads matters. This is what drill calibration procedure is for.

## When I need a calibration?

1. If you see a significant offset between engraved center of PTH and a hole itself on a resulting PCB.
2. If you changed a drilling bit, resat it, or performed any other operation involving loosening or fastening engraver's chuck.
3. If you adjusted a set screw on a laser assembly.
4. If you're just bored.

## What I need to calibrate?

1. Prepared (painted) blank. You may reuse old junk, but **unetched** PCBs, if there is still enough painted area.
2. Microscope or a decent looking glass.

## Step 1: Fabricate a calibration sample.

1. Set a new drill bit in place.
2. Clamp a blank on a table. Make sure that there at least 15x15mm of blank is within the working area.
3. Put PPE on.
4. Find a "drill-calibration.gcode" file in past jobs. If it's missing – upload the one from the repository's `calibration` folder.
5. Manufacture this job as usual.

## Step 2: Inspect.

Okay, now you have a freshly fabricated calibration pattern. Let's put it under the microscope.

You'll see five drilled holes and engraved circles around them.

- Holes are aligned as a perfect + (plus) figure.
- Central circle is also aligned to the grid, and must be coaxial with a central hole
- Side circles have a 0.1mm offset, each to a different axis.

In a perfect case, central home must be perfectly centred within its circle – that's your goal.

Side circles act as visual cues, helping you determine direction and value of correction:

<img width="600" alt="Layout of drill calibration offset pattern" src="https://github.com/user-attachments/assets/e216339b-c7fb-49c9-8722-982aee273fd6" />

## Step 3: Measure.
Using microscope and ruler, measure an approximate correction required to align central hole in centre of its circle.

Let's assume that our central group looks like this:

<img width="600" alt="SCR-20260112-tlqm" src="https://github.com/user-attachments/assets/24f66cde-6421-4a64-abbb-07ebc7dbdd70" />

We see that the circle is offset to the top left. 

Yellow rectangular represents a correction we need to apply to re-center circle and a hole.

Note that we're offsetting DRILL to LASER, not vice versa. So correction is "how much drill must offset to be in center of the circle?"

We measure that the yellow rectangular dimensions are 0.1x0.2mm, so the drill is 0.1mm too right, and 0.2mm too low.

To counteract it, we need our drill to offset X-0.1mm, and Y+0.2mm. This is our correction.

## Step 4: Correct.

1. Reveal "Configuration" tab in Fluidd.
2. Open editor for `printer.cfg` file.
3. Find a `# @bksp: change laser-drill offset here` comment in the file.
4. On the next line you'll find a `SET_GCODE_OFFSET X=41.99 Y=-16.14` command. You'll have different X/Y values here.
5. Apply the correction to that values. So, for X we have `41.99 - 0.10 = 41.89` and for Y `-16.14 + 0.20 = 15.94`
6. Press "Save and Restart"

After restart, machine should be aware of your correction. You may either:

1. Proceed straight to fabricating your board.
2. Go to Step 1 and perform calibration again, validating and precising your corrections.