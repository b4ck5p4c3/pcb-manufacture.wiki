As we typically use a 0.6mm drill bit, even small misalignments between the centres of the laser and engraver heads matter. This is what the drill calibration procedure addresses.

## When do I need calibration?

1. If you observe a significant offset between the engraved centre of a PTH and the hole itself on the resulting PCB.
2. If you've changed the drilling bit, reseated it, or performed any other operation involving loosening or tightening the engraver's chuck.
3. If you've adjusted a set screw on the laser assembly.
4. If you're simply too bored.

## What do I need?

1. A prepared (painted) blank. You may reuse junk but unetched PCBs, provided there's still sufficient painted area.
2. A microscope or decent magnifying glass.

## Step 1: Fabricate a calibration sample

1. Install a fresh drill bit.
2. Clamp the blank onto the table. Ensure that at least 15×15mm of the blank lies within the working area.
3. Put on your PPE.
4. Locate the "drill-calibration.gcode" file in past jobs. If it's missing, upload the one from the repository's `calibration` folder.
5. Manufacture this job as usual.

## Step 2: Inspect

You now have a freshly fabricated calibration pattern. Let's examine it under the microscope.

You'll see five drilled holes with engraved circles around them:

- The holes are arranged in a perfect + (plus) configuration.
- The central circle aligns to the grid and should be coaxial with the central hole.
- The four side circles each have a 0.1mm offset along different axes.

Ideally, the central hole should be perfectly centred within its circle—that's your goal.

The side circles serve as visual references, helping you determine the direction and magnitude of any correction needed:

<img width="600" alt="Layout of drill calibration offset pattern" src="https://github.com/user-attachments/assets/e216339b-c7fb-49c9-8722-982aee273fd6" />

## Step 3: Measure

Using the microscope and ruler, measure the approximate correction required to align the central hole with the centre of its circle.

Let's assume our central group looks like this:

<img width="600" alt="SCR-20260112-tlqm" src="https://github.com/user-attachments/assets/24f66cde-6421-4a64-abbb-07ebc7dbdd70" />

We observe that the circle is offset towards the top left.

The yellow rectangle represents the correction we need to apply to recentre the circle and hole.

Note that we're offsetting the DRILL relative to the LASER, not vice versa. The correction answers: "How much must the drill offset to be at the centre of the circle?"

We measure the yellow rectangle's dimensions as 0.1×0.2mm, indicating the drill is 0.1mm too far right and 0.2mm too low.

To counteract this, we need the drill to offset by X−0.1mm and Y+0.2mm. This is our correction.

## Step 4: Apply correction

1. Navigate to the "Configuration" tab in Fluidd.
2. Open the editor for the `printer.cfg` file.
3. Locate the `# @bksp: change laser-drill offset here` comment.
4. On the following line, you'll find a `SET_GCODE_OFFSET X=41.99 Y=-16.14` command. Your X and Y values will differ.
5. Apply the correction to these values. For our example: X becomes `41.99 − 0.10 = 41.89` and Y becomes `−16.14 + 0.20 = −15.94`
6. Press "Save and Restart".

After restarting, the machine will recognise your correction. You may then either:

1. Proceed directly to fabricating your board.
2. Return to Step 1 and perform the calibration again to validate and refine your corrections.