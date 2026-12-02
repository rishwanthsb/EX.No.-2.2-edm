# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date : 4/11/2026

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload

PROCEDURE: 
 
Step 1: Setting Up the Working Environment 
 
1. Open the CAD software and create a new part file (.prt or .sldprt). 
 
2. Change the unit system to MMGS (Millimeter, Gram, Second). 
 
 
 
 
Step 2: Creating the Base Plate 
 
1. Choose the Top Plane and start a new sketch. 
 
2. Draw two circles of diameter 16 mm (Ø16), positioned equally along the centre axis. 
 
3. Create concentric outer arcs with a radius of 18 mm (R18), maintaining a centre-to-centre 
distance of 56 mm between the circles. 
 
4. Join the outer arcs using tangent lines to obtain the slot-shaped base profile. 
 
5. Use the Extrude Boss/Base command to raise the sketch to a height of 8 mm.
   
   <img width="725" height="523" alt="image" src="https://github.com/user-attachments/assets/d57b87dd-85f0-4faa-a6d7-1affd787f911" />

Step 3: Creating the Vertical Block 
 
1. Select the top face of the base plate and begin a new sketch. 
 
2. Draw a rectangle having a width of 40 mm and a thickness of 10 mm. 
 
3. Set the vertical block height to 32 mm above the base plate. 
 
4. Use the Extrude Boss/Base command to form the solid vertical support.

   <img width="666" height="303" alt="image" src="https://github.com/user-attachments/assets/817799dc-1f4c-478f-a5c9-0b40a05843ae" />

Step 4: Creating the Triangular Support Rib (Stiffener) 

1. Select the Right Plane or the centre symmetry plane of the component.
   
2. Start a sketch and draw a right-angled triangle connecting the vertical block with the top 
surface of the base plate.

3. Choose the Rib Feature or Extrude MidPlane option.
   
4. Set the thickness of the rib to 12 mm.
   
5. Click OK to generate the triangular support rib.
    
Step 5: Creating the Upper Cantilever Arm

1. Select the front face of the vertical block and open a new sketch.
   
2. Draw a rectangle using the following dimensions: - Extension length: 32 mm - Height/Thickness: 10 mm - Width: 40 mm
    
3. Ensure that the arm extends horizontally forward from the vertical block.
    
4. Use Extrude Boss/Base to form the solid horizontal cantilever arm.
   
5. Click OK to finish the feature.
    
Step 6: Creating the Upper Cylindrical Boss and Centre Hole 

1. Select the top face of the upper cantilever arm and create a new sketch.
    
2. Draw a circle with a diameter of 30 mm (Ø30) at the front end of the arm.
   
3. Use Extrude Boss/Base to extend the circle upwards by 10 mm.
   
4. Select the top face of the newly created cylinder and start another sketch.
    
5. Draw a concentric circle with a diameter of 20 mm (Ø20).

6. Choose Extruded Cut and set the end condition to Through All.
    
7. Click OK to create the central hole.

	<img width="782" height="358" alt="image" src="https://github.com/user-attachments/assets/f6fd564f-5069-4104-856b-35597c3791a0" />

Step 7: Final Inspection and Saving the File 

1. Check the Feature Tree to confirm that all features are created correctly and the sketches are 
fully constrained.

2. Compare the dimensions with the original engineering drawing.
   
3. Apply the required appearance or material, such as Magenta/Purple colour, if necessary.
   
4. Inspect the completed 3D model from different views to check for errors.
   
5. Select File → Save As.
   
6. Enter the file name as Mechanical_Bracket.SLDPRT.
    
7. Choose the required folder and click Save.






 



## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198523331-05ace360-502b-4569-b9b4-31c60e3cd554.png)

Output:

The 3D solid model of the given mechanical bracket is created using Fusion 360.

   <img width="800" height="486" alt="image" src="https://github.com/user-attachments/assets/0b84e6f1-a022-41ec-bd98-40926f55ad89" />

   <img width="756" height="550" alt="image" src="https://github.com/user-attachments/assets/4e276031-63a2-47de-aa8c-6090f4ca97fb" />



## RESULT: 

Thus, the given mechanical bracket is successfully modelled and drafted using Fusion 360 
software.



