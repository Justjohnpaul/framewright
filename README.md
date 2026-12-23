# Framewright

Design 3D-printable Shaker trim for flat kitchen cupboard doors. The trim forms a raised frame around the existing door, leaving the original surface visible in the centre.

**[Open Framewright in your browser](https://justjohnpaul.github.io/framewright/)**

![Framewright showing a 600 × 720 mm door divided into 14 pieces with dovetail joints](screenshots/designer.png)

## Design a matching set

1. Measure each door face in millimetres. Enter its width and height.
2. Choose a frame width, thickness and edge inset. Keep these three settings the same across doors for a consistent look.
3. Choose full strips or segmented pieces. For segmented trim, enter the smaller usable dimension of your print bed, allowing room for brims.
4. Check the front and angled previews. Toggle the cuts to see where the joints fall.
5. Print the **Test joint pair** and adjust the clearance before downloading the full set.

In the example above, a 1 mm inset gives a 598 × 718 mm frame. The 60 mm trim leaves a 478 × 598 mm opening. The pieces fit a 210 mm usable bed.

## Handles and screw holes

Choose **Add corner handle** to fit an existing knob, reuse a vertical two-hole pull or print a separate round knob. Select the corner as viewed from the front. To match existing holes, untick **Centre first hole on corner** and enter the measured offsets.

Framewright adds 4.5 mm clearance holes to the trim for M4 screws. Check alignment with the door before bonding. For the printed knob, match the pocket to your heat-set insert and check the suggested screw length against your hardware.

![Printed knob settings showing door thickness, insert pocket and a calculated 29 mm screw length](screenshots/knob.png)

## Downloads

| File | Use |
| --- | --- |
| Parts ZIP | Individual STL files, full-size SVG trim outlines and a CSV cut list. Handle designs include fitting notes. |
| Assembled frame STL | Check the overall layout before printing. |
| Test joint pair STL | Check the fit of the drop-in dovetails on your printer. |

Import at 100% scale in millimetres. Dry-fit the pieces before applying adhesive. The dovetails align the sections while the adhesive holds them to the door.

## Run offline

Download `index.html` and open it in a browser. The generator runs locally without a build step or server.

Created by [Justjohnpaul](https://github.com/Justjohnpaul) · [Buy me a coffee](https://buymeacoffee.com/justjohnpaul)
