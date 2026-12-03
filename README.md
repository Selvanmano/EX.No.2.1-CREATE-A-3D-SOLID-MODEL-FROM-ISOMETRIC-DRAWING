# EX.No.2.1  CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date:13.10.26

## AIM
To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE
Step 1: Creating the Main Body 
Objective: Create the primary rectangular housing of the camera. 
1. Create Sketch: Click on Create Sketch and select the Front Plane (XY plane). 
2. Draw Rectangle: Select the Two-Point Rectangle tool from the sketch palette. Click on the 
origin (0,0), drag outwards, and set dimensions: 
.Width: 100 mm 
.Height: 50 mm

<img width="702" height="486" alt="image" src="https://github.com/user-attachments/assets/799b9fb3-f532-46cc-806c-b4804978fad3" />

3.Finish Sketch: Click Finish Sketch in the top right toolbar. 
4. Extrude 1 Details: 
.0 Press E (or go to Create > Extrude). 
.Ο Select the rectangular profile. 
.Direction: One-side 
.Distance: 35 mm (Depth of the main camera body based on the top-view layout dimensions). 
Operation: New Body 
Click OK. 


<img width="372" height="510" alt="image" src="https://github.com/user-attachments/assets/88dfd9e5-f1e8-4bb2-8cab-207a49368ae8" />


<img width="720" height="596" alt="image" src="https://github.com/user-attachments/assets/5d0e6a16-52e7-4724-8409-e9ab52fc2ad7" />


Step 2: Creating the Main Camera Lens 
Objective: Model the prominent circular lens protruding from the front of the camera body. 
1. Create Sketch: Click Create Sketch and select the Front Face of the main camera body as 
your sketch plane. 
2. Draw Circle: Select the Center Diameter Circle tool (C). 
                 .Locate the center point by snapping to the vertical centerline of the front face. 
                 .Draw a circle with a diameter of 50 mm . 
                 .Add dimension constraints to position it centrally if necessary.


<img width="678" height="510" alt="image" src="https://github.com/user-attachments/assets/7767a079-97b1-4e2a-b986-3e43b301f990" />

3. Finish Sketch: Click Finish Sketch. 
4. Extrude 2 Details: 
. Press E to open the Extrude dialog box. 
. Select the circular profile of the lens. 
Direction: One-side 
Distance: 
20 mm (as specified for the lens protrusion depth in the drawing). 
Operation: Join (so it merges smoothly with the main body). 
Click OK.

<img width="367" height="451" alt="image" src="https://github.com/user-attachments/assets/c7b7d137-1d7a-4fe9-8ced-01ec2cfcb5b0" />


<img width="728" height="590" alt="image" src="https://github.com/user-attachments/assets/1a63c802-06b0-4197-bee3-486502b52d0d" />

Step 3: Creating the Top-Right Circular Button 
Objective: Model the cylindrical control button located on the top right surface. 
1. Create Sketch: Click Create Sketch and select the Top Face of the main camera body. 
2. Draw Circle: 
Use the Center Diameter Circle tool (C). 
Position the circle using sketch dimensions: 15 mm from the right edge and 15 mm from the 
back edge (referencing the layout dimensions). 
Set the diameter to 20 mm.

<img width="488" height="580" alt="image" src="https://github.com/user-attachments/assets/2ed3be5c-fd1b-4812-ae33-220f672b4142" />

3. Finish Sketch: Click Finish Sketch. 
4. Extrude 4 Details: 
Press E and select the circular profile. 
Distance: 5 mm (height of the button protrusion). 
Operation: Join. 
Click OK.

<img width="357" height="457" alt="image" src="https://github.com/user-attachments/assets/c0bb9790-9e5a-40a8-8abb-0aeee2320c95" />


<img width="363" height="325" alt="image" src="https://github.com/user-attachments/assets/c49f7a95-748d-46ed-b522-28f8eb016a06" />

Step 4: Creating the Top-Left Square Button 
Objective: Model the square-shaped functional button/flash housing on the top left of the 
camera body. 
1. Create Sketch: Click Create Sketch and select the Top Face of the main camera body. 
2. Draw Square: 
Use the Center Rectangle or Two-Point Rectangle tool. 
Position it with dimensions: 15 mm from the left edge and 15 mm from the back edge. 
Set the dimensions of the square to 15 mm×15 mm.

<img width="537" height="483" alt="image" src="https://github.com/user-attachments/assets/b0a8473a-41a4-4983-8be5-22e0145ccd4d" />

3. Finish Sketch: Click Finish Sketch. 
4. Extrude 5 Details: 
Press E and select the square profile. 
Distance: 5 mm (height of the square button). 
Operation: Join. 
Click OK.

<img width="360" height="455" alt="image" src="https://github.com/user-attachments/assets/db90a3b5-0efb-4968-9e9f-5bd8546685ee" />

<img width="353" height="240" alt="image" src="https://github.com/user-attachments/assets/9c50aae8-3b78-4d25-909d-2054c7a00f05" />

STEP 5: Creating the Top Central Prism / Viewfinder Housing (Extrude & Chamfer) 
Objective: Model the raised central housing block on top of the camera and shape its front 
profile with a 45 bevel. 
1. Sketching and Extruding the Housing Block 
Select Sketch Plane: Click Create Sketch in the top toolbar and select the Top Face of the main 
camera body. 
Draw Profile: Select the Two-Point Rectangle tool, draw the footprint on the top face, and apply 
dimensions based on the drawing: 
Width: 30mm 
Depth/Length: 30mm 
Position: Offset 10mm forward from the rear edge of the camera body and horizontally 
centered. 
Finish Sketch: Click Finish Sketch. 
Extrude: Press E, select the rectangular profile, set the Direction to One-side, enter a Distance 
of 10mm (housing height), set the Operation to Join, and click OK.

<img width="418" height="307" alt="image" src="https://github.com/user-attachments/assets/84170197-2446-4d7b-a980-569ad4b2f2a2" />

3. Applying the 45 Chamfer 
Access Tool: Go to the top menu and select Modify > Chamfer. 
Select Edge: Click on the top-front horizontal edge of the newly extruded housing block. 
Configure Settings: Set the chamfer type to Distance and Angle, and enter an angle of 45 to 
match the drawing's specified bevel. 
Finalize: Review the preview to ensure the slanted prism shape is correct, then click OK.

<img width="262" height="725" alt="image" src="https://github.com/user-attachments/assets/21a0392f-f2f5-4fc0-9011-27bc25847de9" />

<img width="561" height="446" alt="image" src="https://github.com/user-attachments/assets/ec243342-3266-49ce-b273-e0c255294efb" />

<img width="698" height="458" alt="image" src="https://github.com/user-attachments/assets/bacb32a9-f31c-4213-8267-f20c063aa810" />

## Output

<img width="705" height="565" alt="image" src="https://github.com/user-attachments/assets/fcaf55b7-ff3b-489e-9163-11337a254c92" />

<img width="756" height="548" alt="image" src="https://github.com/user-attachments/assets/3ea1de7c-ad38-4455-8263-0d710575c873" />

## Result
Thus, the 3D model is created from given isometric drawing.


