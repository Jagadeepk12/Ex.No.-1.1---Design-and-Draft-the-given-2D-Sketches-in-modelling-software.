# Ex.No.-1.1-Design and Draft the given 2D Sketches in modelling software.
## Date:05-10-2026
## Name:Jagadeep K
## Register No:26015584
## AIM

To model/draw the 2D mechanical component according to the specified
dimensions using CAD software (e.g., AutoCAD) or traditional engineering
drawing tools.

## REQUIREMENTS

  1. Autodesk fusion 360
  2. Windows 10
  3. 16 GB of RAM (integrated graphics recommend 2 GB or more)
  4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
  
## PROCEDURE

Step 1: Set Up Workspace & Reference Axes

1. Set units to millimeters (mm) and precision to 0.00.
2. Draw a vertical center line passing through the vertical axis of symmetry.
3. Establish key horizontal center lines relative to a origin reference (center
of the central profile):
* Top circle center: “65 mm” above the central axis.
* Middle lower horizontal reference: “26 mm” below the central axis.
* Bottom circle center: “24 mm” below the middle horizontal reference (*”50
mm” total below central axis)

<img width="353" height="677" alt="image" src="https://github.com/user-attachments/assets/ec8fe40b-6a99-487f-b9aa-858e7b2b7eff" />

Step 2: Draw the Central Profile (Spline / Keyway Design)

1. Draw the central reference circles from the main origin:
* Inner circle: "$\varnothing 40\text{ mm}$" (Radius = 20 mm).
* Outer pitch circle: "$\varnothing 66\text{ mm}$" (Radius = 33 mm).

2. Create the internal circular cutouts:
* Radius: “𝑅6𝑚𝑚”.
* Position these 𝑅6 semicircular cutouts evenly spaced (Polar Array with 6
items) centered around the central circle profile.

3. Trim unnecessary arcs to form the continuous internal star/spline shape.

<img width="656" height="670" alt="image" src="https://github.com/user-attachments/assets/179021a0-3e27-4c00-b2c9-ff3f393930a7" />

Step 3: Draw Outer Lugs & Circular Ends

1. "Top Lug:"
* At 65𝑚𝑚 above the center, draw an inner hole of "$\varnothing 20\text{
mm}$" (𝑅10𝑚𝑚) and an outer boundary circle of "$\varnothing 32\text{
mm}$" (𝑅16𝑚𝑚)

2. "Bottom Center Lug:"
* At 50𝑚𝑚 below the main center along the vertical center line, draw an
inner hole of "$\varnothing 10\text{ mm}$" (𝑅5𝑚𝑚) and outer arc of
"$\varnothing 20\text{ mm}$" (𝑅10𝑚𝑚).

3. "Left and Right Lower Lugs:"
* Locate centers at horizontal distance "47𝑚𝑚" left and right of vertical
center line, and vertical distance "26𝑚𝑚" below the main center.
* Left side: Inner hole radius "𝑅7𝑚𝑚", outer curve radius "𝑅10𝑚𝑚".
* Right side: Outer curve radius "𝑅10𝑚𝑚" with symmetric layout

Step 4: Draw Connecting Tangent Arcs & Fillets

1. "Upper Outer Curves:"
* Connect top lug outer boundary to central profile using concave arcs of
radius "𝑅64𝑚𝑚" on both left and right sides (using Tangent-Tangent-Radius
/ TTR Fillet).

2. "Lower Outer Tangent Arcs:"
* Draw connecting fillets between the central body and side lugs:
* Left side transition fillet: "𝑅20𝑚𝑚".
* Right side transition fillet: "𝑅10𝑚𝑚".

* Draw the bottom arc linking the bottom center lug to side lower lugs with
radius "𝑅20𝑚𝑚"

<img width="313" height="605" alt="image" src="https://github.com/user-attachments/assets/c665664e-12d0-4b09-8b17-a0844231866a" />

Step 5: Trimming and Dimensioning"

1. Use the "Trim" tool to remove all construction lines, overlapping arcs,
and internal geometric entities.
2. Apply centerlines to all circular holes.
3. Add key dimensions as shown in the diagram ($\varnothing 20$,
$\varnothing 32$, $\varnothing 40$, $\varnothing 66$, 𝑅64, 𝑅20, 𝑅10, 𝑅7,
𝑅6, and linear offsets 65, 26, 24, 47).

<img width="415" height="637" alt="image" src="https://github.com/user-attachments/assets/968b5713-8f06-4903-9837-2df3cd9fd1f5" />


## OUTPUT

<img width="1177" height="825" alt="image" src="https://github.com/user-attachments/assets/0f3f8402-2eb6-41e3-aab2-38767669c2cd" />

<img width="965" height="802" alt="image" src="https://github.com/user-attachments/assets/8338696e-dae2-4c55-bab8-2e0253c12942" />



## RESULT
Thus the given sketch is drawn and drafted using fusion 360 tool.
