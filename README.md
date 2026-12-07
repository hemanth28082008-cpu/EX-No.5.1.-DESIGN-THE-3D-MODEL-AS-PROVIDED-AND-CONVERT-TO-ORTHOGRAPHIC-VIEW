# EX No.5.1.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:20/11/2026

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

1. Open Autodesk Fusion 360, start a new design and set the units to mm. In the Solid tab, select the TOP plane and click CREATE > Create Sketch.
2. Sketch the base: CREATE > Slot > Center to Center Slot. Draw a slot of radius 38 mm with a horizontal centre distance of 100 mm. Click FINISH SKETCH.

<img width="833" height="453" alt="Screenshot 2026-12-07 180721" src="https://github.com/user-attachments/assets/377804e5-d34f-4bb9-a68d-e582639878a3" />

   
4. Extrude the slot: CREATE > Extrude. Start = Profile Plane, Direction = One Side, Distance = 15 mm, Operation = New Body. Click OK.
5. Flange 1 sketch: select the top face of the base and create a sketch. Draw a centre circle of diameter 55 mm and two circles of diameter 24 mm (R12) at the extreme ends. Join the circles with lines and apply the Tangent constraint.

<img width="612" height="316" alt="Screenshot 2026-12-07 180731" src="https://github.com/user-attachments/assets/a0fc7254-13b1-47f6-ae54-2a50c0bb7043" />


6. Extrude flange 1: select the flange profile and extrude 40 mm with Operation = Join, Direction = One Side.
7. Flange 2 sketch: create a sketch on the bottom view. Draw a centre circle of diameter 55 mm and two end circles of diameter 20 mm (R10), 45 mm above and below the centre. Join them with tangent lines using the Tangent constraint.
8. Extrude flange 2: select the sketch profile and extrude 25 mm with Operation = Join, Direction = One Side.
9. Cut the central hole: select the central circle profile and use Extrude with Distance = -30 mm, Operation = Cut, Direction = One Side.


<img width="321" height="386" alt="Screenshot 2026-12-07 180736" src="https://github.com/user-attachments/assets/2a2dc13f-0593-456a-83b0-2cf0f3a72f46" />

<img width="910" height="542" alt="Screenshot 2026-12-07 180750" src="https://github.com/user-attachments/assets/6f41747c-7975-46c2-845f-ddea7763b058" />


10. Central cylindrical structure: sketch on the top face of flange 1 and draw circles of diameter 55 mm, 46 mm and 40 mm. Extrude 10 mm with Operation = Join.
11. Slope on the upper circular surface: MODIFY > Chamfer, select the upper circular face. Type = Distance and Angle, Distance = 3 mm, Angle = 30°, Corner Type = Chamfer.
12. Middle structure: CONSTRUCT > Offset Plane, Distance = 30 mm. Sketch circles of diameter 20 mm and 10 mm from the centre point and extrude 20 mm with Operation = Join.
13. Fan wings: sketch circles of diameter 40 mm and 20 mm from the centre and draw one rectangular fan wing. Use CREATE > Circular Pattern with Distribution = Full and Quantity = 4, then extrude 15 mm with Operation = Join.
   
  
 <img width="832" height="472" alt="Screenshot 2026-12-07 180815" src="https://github.com/user-attachments/assets/583ecb09-7226-4221-a056-1a4678a383c0" />


<img width="522" height="466" alt="Screenshot 2026-12-07 180805" src="https://github.com/user-attachments/assets/ab7eb641-5e82-484d-8858-a6ffdf5383eb" />



17. Side slopes: sketch on the top surface of the base and draw the rectangular bottom base on both sides with height 8 mm. Extrude 40 mm (Join), then use MODIFY > Chamfer with Type = Two Distance (26 mm and 40 mm), Corner Type = Chamfer.
18. Bottom rectangular space and fillets: sketch on the bottom face of the base with a Center Rectangle of 110 mm × 55 mm and extrude -3 mm (Cut). Then use MODIFY > Fillet on the 4 edges with 2 mm, Tangency Weight = 1.00, Corner Type = Rolling Ball.
19. Orthographic drawing: click File > New Drawing > From Design (ISO, A3 or A4, scale 1:1). Place the base view, then add top, front and side views, the sections A-A, B-B and C-C, and the isometric view. Add dimensions, enter the title block (Created by: Hemanth Raj, 12-11-2026), and export the sheet as PDF.


<img width="1337" height="770" alt="Screenshot 2026-12-07 182538" src="https://github.com/user-attachments/assets/feba87b7-0dd1-4446-a801-080125d2a237" />


## INPUT

![image](https://user-images.githubusercontent.com/113594316/199408705-ed302b2a-90c3-41c0-9cc4-791a93366e2a.png)

## OUTPUT

<img width="1015" height="717" alt="Screenshot 2026-12-07 181232" src="https://github.com/user-attachments/assets/7df0ff93-ccb5-4ff4-8168-b5c536b8fda9" />

## RESULT:
Thus, the given 3D model is converted into orthographic view.


