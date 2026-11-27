# Ex.No.-1.1-Design and Draft the given 2D Sketches in modelling software.

## AIM

To sketch the given drawing with dimensions using fusion 360 tool.

## REQUIREMENTS

  1. Autodesk fusion 360
  2. Windows 10
  3. 16 GB of RAM (integrated graphics recommend 2 GB or more)
  4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
  
## PROCEDURE:
## Step 1: Start the sketch:

Open a new design, then choose Create Sketch and pick the XY plane.
Draw a vertical line through the origin (L) and make it a Construction line (select it and press X). This is the centreline and symmetry axis.
Draw a Center Diameter Circle (C) at the origin with Ø66, then a concentric one with Ø40.
Place a circle centre on the vertical line 65 mm above the origin. Draw Ø32 and Ø20 concentric circles there.
Draw a horizontal construction line 26 mm below the origin, then place the next circle centre on it at 47 mm to the left of the vertical line. Draw Ø14 and Ø20 circles here.
Place a circle centre on the vertical line 24 mm below the 26 mm line (50 mm below the origin). Draw Ø10 and Ø20 concentric circles.
Add dimensions with D. For the Ø values, click the circle and type the value. For the 65, 26, 24 and 47 values, click the two points or lines and type the value.
<img width="1518" height="1505" alt="Screenshot 2026-11-27 150745" src="https://github.com/user-attachments/assets/c6395622-7145-4903-acd9-77e25596c0e6" />

## Step 2: Finish dimensioning the base layout:

All circles should now be fully constrained, shown by the sketch lines turning from blue to black. This is also the stage where the left boss (Ø14 / Ø20) gets its 47 mm horizontal dimension.

<img width="1496" height="1305" alt="Screenshot 2026-11-27 150806" src="https://github.com/user-attachments/assets/3cd62add-723d-4fa2-83f1-d2d87c78b5f1" />


## Step 3: Add the large tangent circle and the blending circles:

Draw a Ø128 circle on the left side.
Use the Tangent constraint to make it tangent to the top circle (Ø32) and to the middle circle (Ø66).
Draw a small Ø20 circle between the large circle and the left boss.
Make this circle tangent to both the Ø128 circle and the left boss circle. This forms the concave blend on the left side.

<img width="1876" height="1314" alt="Screenshot 2026-11-27 150901" src="https://github.com/user-attachments/assets/7ed173d0-4acc-4777-85e9-d023a9ad74c0" />


## Step 4: Add the bottom blending arc and trim :

Draw a Ø40 circle at the lower left.
Make it tangent to the left boss circle and to the bottom circle.
Use Trim (T) to remove the extra pieces of circle, so only the outer profile remains. Trim also removes the overlapping part of the construction line.

<img width="1437" height="1514" alt="Screenshot 2026-11-27 150930" src="https://github.com/user-attachments/assets/f2cc3549-ea14-4d9e-bc6c-52bc0d12289c" />


## Step 5: Mirror to complete the outline:

Use Create > Mirror and select all the profile curves on the left side.
For the Mirror Line, choose the vertical centreline.
Trim any leftover arcs. You now have a closed, symmetric outline with bosses at the top, the bottom, the left and the right.
The small ring at the right boss is the mirrored Ø14 / Ø20 pair.

<img width="1361" height="1323" alt="Screenshot 2026-11-27 151006" src="https://github.com/user-attachments/assets/06222fdf-c8d3-4df4-bbb1-a3cfa348a578" />


## Step 6: Start the cutout in the middle:

Make sure the Ø40 circle at the centre is the base for the cutout.
Draw a small Ø12 circle centred on the Ø40 circle at the top (12 o'clock position).
Dimension it as Ø12.

<img width="1455" height="1329" alt="Screenshot 2026-11-27 151029" src="https://github.com/user-attachments/assets/0e0803ac-45b6-4dda-96ff-80bbe4b018c6" />


## Step 7: Pattern the cut shapes :

Go to Create > Circular Pattern.
Select the Ø12 circle as the object and the origin as the centre point.
Set the quantity to 6 and the angle to 360°.
Trim the arcs so that the Ø40 circle is cut by six scallops, giving the gear-like or star-like opening.
<img width="1372" height="1302" alt="Screenshot 2026-11-27 151051" src="https://github.com/user-attachments/assets/97bf85fa-cabe-4b19-8f70-1d059bae5308" />


## Step 8: Finish:

Check that every closed region is shaded blue, which means it is a valid profile.
Click Finish Sketch.
For a 3D part, use Extrude (E) and select the outer region and the profiles you want. The central scalloped region can be extruded as a cut or left as a hole, depending on your design.
<img width="1395" height="1278" alt="Screenshot 2026-11-27 151059" src="https://github.com/user-attachments/assets/83527a60-f4b6-4df0-acc4-d48820dcda5d" />


## SKETCHS
![image](https://user-images.githubusercontent.com/113594316/198208087-87ed794e-5f1c-4583-82e0-f29699dfc305.png)

## OUTPUT
<img width="2106" height="1487" alt="EXP1 1" src="https://github.com/user-attachments/assets/803d69fe-0794-4cc2-99a9-4937d6b3254b" />


## RESULT
Thus the given sketch is drawn and drafted using fusion 360 tool.
