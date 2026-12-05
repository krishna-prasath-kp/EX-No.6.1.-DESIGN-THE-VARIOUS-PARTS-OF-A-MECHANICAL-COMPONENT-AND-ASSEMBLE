# **EX. NO. 6.1: DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE**

Register Number : 26017238

Name : Krishna Prasath P

Department : Information Technology

## **AIM**

To design the various parts of a mechanical component, assemble them using a bottom-up approach, and convert the assembly into orthographic views.

## **REQUIREMENTS**

1. Autodesk Fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload

## **COMMANDS USED**

### **ALIGN**

The Align tool allows you to align, distribute, or organize selected elements, annotations, tags, and text along a specified axis. The Arrange feature automatically places tags around the current view. The Align plug-in for Autodesk Revit can help save time when producing complex drawings with many annotations.

### **DERIVE**

Insert design elements such as components, bodies, sketches, work geometry, flat patterns, or parameters from another design. The inserted elements update when the original design changes.

### **MOVE**

Move a selected face, body, sketch, or construction geometry by a specified distance or angle. Select the objects to modify, then specify the distance or angle. Use **Set Pivot** to reposition the manipulator.

## **PROCEDURE**

1. Open Autodesk Fusion 360 and create a new design. Set the units to millimetres, then save the file using the required name.
2. **Component 1 — Base plate:** Select the Top Plane and click **Create Sketch**. Use the Line tool to draw the plate outline with edges of 20, 30, 25, and 20 mm; slanted edges of 26.47, 26.47, and 20.62 mm; and a stepped cut-out measuring 14.2 and 27.8 mm. Confirm the overall size is 65.29 × 63.41 mm. Apply dimensions with **Sketch Dimension**, then use **Fillet** to add the R3 corner.

<img width="675" height="678" alt="image" src="https://github.com/user-attachments/assets/d1050dc7-886e-40e2-a367-97f8d453d2ff" />

3. In the same sketch, use **Center Diameter Circle** to draw the two Ø6 holes in the upper-left positions and the Ø4 holes at the other marked positions. Use **Slot (Center to Center)** to draw the 15 mm slot. Position the holes and slot as shown in the drawing, then click **Finish Sketch**.
4. Click **Extrude** and select the profile, leaving the holes and slot unselected. Enter 4 mm, choose **New Component** under Operation, then click **OK**.
5. **Component 2 — Gear linkage:** Select the Top Plane and click **Create Sketch**. Draw the gear as an R15 circle with an R3 hole at its centre. Use the Line tool and Tangent constraints to draw the arm below it, ending in a bottom circle of R5 with an R3 hole. The overall size should be 71.97 mm long and 31.97 mm wide.
6. Draw the gear teeth around the circumference as shown in Detail A (4:1). Sketch one tooth using dimensions of 1, 0.71, 1.54, 2.06, and 0.47 mm. Use **Circular Pattern** to repeat it around the centre point, then use **Trim** to remove unwanted portions. Click **Finish Sketch**.
7. Click **Extrude**, enter 4 mm, choose **New Component**, then click **OK**. Create the second gear linkage using **Ctrl + C** and **Ctrl + V**, or **Mirror**, so the assembly has two gears that mesh with each other.

<img width="372" height="388" alt="image" src="https://github.com/user-attachments/assets/e2b0e2cc-70d1-4532-8e70-0791ad9238bb" />

8. **Component 3:** Select the Top Plane and click **Create Sketch**. Draw two end circles with their centres 45 mm apart. Join them with two tangent lines, using the Line tool and Tangent constraint to form a neck 36.34 mm long. Add a Ø6 hole at the centre of each end circle. The overall length should be 55 mm. Click **Finish Sketch**.
9. Click **Extrude**, enter 4 mm, choose **New Component**, then click **OK**. Create the second link by copying the component with **Ctrl + C** and **Ctrl + V**.
10. **Component 4:** Select the Top Plane and click **Create Sketch**. Use the Line tool to draw the finger profile with long edges of 113 and 74 mm; notch dimensions of 12, 30, and 4.59 mm; angles of 44.96° and 154.44°; and tip dimensions of 7 and 9.9 mm. Draw the bottom end with an R6 curve and two R3 holes 25 mm apart. The overall size should be 149.84 × 58.99 mm. Use **Fillet** to add the R3 corners, then click **Finish Sketch**.
11. Click **Extrude**, enter 10 mm, choose **New Component**, then click **OK**. Create the second finger by copying the first or using **Mirror** to make the opposite hand.
12. **Assembly:** Open the Assemble menu and click **Joint**. Select the hole centres or faces to connect. Set the joint type to **Revolute** for the gear linkages on the base plate, the links on the gear arms, the fingers, and the fingers on the base plate. Use **Rigid** only for parts that should not move. Finally, use **Motion Link** or drag the arm to check that the two gears mesh properly.

<img width="500" height="616" alt="image" src="https://github.com/user-attachments/assets/ad5b9825-d47b-4b00-9725-fccd1bb2712d" />

13. Check that all parts move properly and do not overlap or interfere with one another.
14. When everything looks correct, switch to the Drawing workspace and create an ISO-standard drawing. Add the front, side, and isometric views, along with the dimensions and a parts list showing Item, Qty, Part Number, and Material: Steel. Check the views, then save the drawing.

## **INPUT**

<img width="711" height="477" alt="image" src="https://github.com/user-attachments/assets/6514726f-8f43-4e93-b8b8-cff1387dfccb" />
<img width="723" height="508" alt="image" src="https://github.com/user-attachments/assets/a0bdc1a4-e176-4a5f-883c-6ac69ed9cd5e" />
<img width="751" height="523" alt="image" src="https://github.com/user-attachments/assets/f48b0f06-1afd-46b8-aeef-c12acbff8113" />
<img width="768" height="577" alt="image" src="https://github.com/user-attachments/assets/09335659-71dc-44f4-a49a-980dd0ceac62" />
<img width="680" height="357" alt="image" src="https://github.com/user-attachments/assets/89d3804e-5acf-475e-8772-24065230c329" />



## **OUTPUT**

<img width="687" height="435" alt="image" src="https://github.com/user-attachments/assets/0074a9ed-2780-4303-a20d-5c7e8350ed61" />
<img width="731" height="515" alt="image" src="https://github.com/user-attachments/assets/743cf8ce-50a2-42fb-80ab-fb9fbaff92f0" />

## **RESULT**

Thus, the various parts of a mechanical component have been designed and assembled using a bottom-up approach, and shown in orthographic views.
