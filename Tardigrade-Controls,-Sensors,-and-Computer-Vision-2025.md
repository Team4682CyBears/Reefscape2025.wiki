Note: This document can be found at https://tinyurl.com/4682Controls2025 or [docs.google](https://docs.google.com/document/d/1r8RZCIm9oAW5cHPcgUnq3qsXemqGFiHNbhcKkQRrx14/edit?usp=sharing)

## Combined Vision and ToF for Reef Branch Detection 

**Goal:** Quickly and accurately align with the reef branch for scoring coral. 

<img align="right" width="20%" alt="image" src="https://github.com/user-attachments/assets/c32188f8-4448-44f3-a9ab-0fc20bb8c7c6" />
 
**Problem:** Vision alone was not accurate enough to align with the branch. Our end effector needs to be aligned within ± 1.25 inches, but our vision was accurate to approximately ± 2.5 inches. 

**Solution:** Use vision to get close to the branch and then switch to using the more accurate Time of Flight (ToF) sensor to detect the reef branch more accurately. 
<br>

<p align="center">
<img width="40%" alt="image" src="https://github.com/user-attachments/assets/cfc18a38-74e1-4382-a478-18f4492a14d4" />
</p>


**Figure 1:** Fiduciaries used to align the robot to the reef branches for scoring coral. First, the robot uses the AprilTag to align to the center point between two branches. Second, the robot increases accuracy by using the Time of Flight (ToF) sensor to get the robot within 1.25 inches of the branch center.


**Our Algorithm:**
1. After pressing the alignment command trigger on the Xbox controller, the driver has 2 seconds to get the robot within visual range of the desired reef tag. 
2. Once an AprilTag is within view of the robot’s camera, the robot autonomously aligns to the tag center based on our vision-fused odometry and on-the-fly path planner trajectory generation. 
3. Next, the co-driver selects to align to the left or right branch. 
4. This command tells the robot to move towards the corresponding branch. The robot stops once ToF sensors detect the reef branch. 
5. Immediately after alignment, the driver can initiate automated scoring or manual scoring, depending on the driver's preference.

