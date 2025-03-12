<p align="center">
<img width="348" alt="image" src="https://github.com/user-attachments/assets/1f9498c7-e562-4335-88bb-f67625d2c39d" />
</p>

Note: This document can be found at https://tinyurl.com/4682Controls2025 or [docs.google](https://docs.google.com/document/d/1r8RZCIm9oAW5cHPcgUnq3qsXemqGFiHNbhcKkQRrx14/edit?usp=sharing)

## Combined Vision and ToF for Reef Branch Detection 

<img align="right" width="20%" alt="image" src="https://github.com/user-attachments/assets/c32188f8-4448-44f3-a9ab-0fc20bb8c7c6" />

**Goal:** Quickly and accurately align with the reef branch for scoring coral. 
 
**Problem:** Vision alone was not accurate enough to align with the branch. Our end effector needs to be aligned within ± 1.25 inches, but our vision was accurate to approximately ± 2.5 inches. 

**Solution:** Use vision to get close to the branch and then switch to using the more accurate Time of Flight (ToF) sensor to detect the reef branch more accurately. 
<br>

<p align="center">
<img width="70%" alt="image" src="https://github.com/user-attachments/assets/cfc18a38-74e1-4382-a478-18f4492a14d4" />
</p>


**Figure 1:** Fiduciaries used to align the robot to the reef branches for scoring coral. First, the robot uses the AprilTag to align to the center point between two branches. Second, the robot increases accuracy by using the Time of Flight (ToF) sensor to get the robot within 1.25 inches of the branch center.


**Our Algorithm:**
1. After pressing the alignment command trigger on the Xbox controller, the driver has 2 seconds to get the robot within visual range of the desired reef tag. 
2. Once an AprilTag is within view of the robot’s camera, the robot autonomously aligns to the tag center based on our vision-fused odometry and on-the-fly path planner trajectory generation. 
3. Next, the co-driver selects to align to the left or right branch. 
4. This command tells the robot to move towards the corresponding branch. The robot stops once ToF sensors detect the reef branch. 
5. Immediately after alignment, the driver can initiate automated scoring or manual scoring, depending on the driver's preference.

<p align="center">
<img width="561" alt="image" src="https://github.com/user-attachments/assets/f6d552c0-1786-4eec-8e53-ff16b3641d52" />
</p>

**Figure 2:** Time of Flight sensors located on the front of the robot used for reef branch alignment. The redundancy of a second sensor is used to ensure accuracy of reef detection.

<p align="center">
<img width="1399" alt="image" src="https://github.com/user-attachments/assets/8ffb7ac5-171c-4284-bf5a-b5f370943fd5" />
</p>

**Figure 3:** Measurement data from ToFs, while the robot is moving back and forth across the reef. The robot starts to the left of the left branch and moves towards the right. It passes the center for the long steady ToF detection region and then senses the right branch. It stops at the branch on the next side of the reef and then it reverses the pattern back in the left direction. The two TOFS are offset by 0.5 inches side-to-side, so we can see one TOF detecting the pole before the other.

<p align="center">
<img width="696" alt="image" src="https://github.com/user-attachments/assets/1fab9895-b4ef-4ba3-a6bd-711fa94c44e9" />
</p>

**Figure 4:** Visual representation of the robot motion during test described above in figure 3.

## Vision-seeded Starting Position 

**Goal:** To determine the starting position when there is no starting information about the robot's yaw. 

**Challenges:**
* AprilTag detection sometimes * has ambiguity, where multiple coordinate solutions exist for a given camera image of an AprilTag.  
* AprilTag estimates are more accurate in the distance estimate (x,y position) than they are in robot rotation (yaw). 
* AprilTag detection is more accurate when seeded with a starting yaw. 

**Our Algorithm:**
While disabled (can assume the robot is stationary)
1. Read AprilTag and record yaw. 
2. Take the median of multiple yaw estimates. (The median is more robust to outliers than the mean.) 
3. Seed the AprilTag detection algorithm with the median yaw. 
4. Read the x,y coordinate estimate from the AprilTag
5. Combine x,y with previous median yaw to get the robot starting pose. 

<p align="center">
<img width="467" alt="image" src="https://github.com/user-attachments/assets/277cb848-ceaa-44a7-8b9e-43decf338aa3" />
</p>

**Figure 5:** The Limelight provides two robot pose estimates (yellow and green rectangles) based on two different modes for April tag vision. The green pose estimate is more accurate for the robot rotation (yaw), while the yellow can be more accurate for x,y location if it is first seeded with the robot's yaw. Our algorithm uses the best of both, first getting an estimate of the robot's yaw from multiple readings of the green pose estimate (rejecting outliers using the median), seeding that estimate into the Limelight, and then reading an accurate position from the yellow pose estimate. 

**Benefits:**
We can start anywhere on the field with a view of an AprilTag while stationary. No need to carefully align the robot in auto. This gives us flexibility to work with different alliance partners for auto starting positions.    

**Corner cases:**
**Problem:** If our robot gets restarted on the field and is not in view of an AprilTag, it will not get a correct starting position. 

**Solution:** A button on the driver controller allows the driver to drive to a tag and then re-initiate the startup sequence. (Requires the robot to be still for <1 second.)

**Automated Coral Handoff from Funnel to End Effector**
* Two redundant sensors at the end of the funnel sense when coral is present. 
* If the elevator is at the STOW position, the robot will automatically feed the coral into the end effector. 
* The robot will stop feeding the coral when the ToF sensors no longer detect the coral. This means that the coral is fed all the way into the coral, but not so far that it falls out. 
* This automated command reduces human error when feeding coral. 

<p align="center">
<img width="432" alt="image" src="https://github.com/user-attachments/assets/6c70b759-5fa7-4ee3-a3c3-b00a7daec1fd" />
</p>

**Figure 6:** Visual image showing how the coral is sensed in the robot’s funnel and then how it is fed into the end effector. Two ToF sensors are used to detect the coral for redundancy.

## Time of Flight (ToF) testing experiment and test jig

**Problem:** Is the ToF sensor accurate enough to sense the branch? With the robot moving at a given speed, there is a risk that the robot drives past the reef too fast for the ToF to sense it. 

**Solution:** Build a test rig to test the ToF accuracy at different speeds, distances, and materials. 

**Roadblocks:** Determining PID values for the motor, reflectivity of the reef vs. the PVC pipe, motor skipping at speeds lower than the robot minimum, and sensor distance inconsistency. (See Appendix A for details.)

**Findings:** ToF senses distance as being about 20% farther than they are, a single ToF fails to detect the branch 1/40 times at test jig speeds above 40 RPM (corresponding to robot speed of 0.48mps), two ToFs fail to detect the branch 1/80 times at speeds above test jig speed of 90 RPM  (corresponding to robot speed of 1.08mps), matte materials cause the ToF to fail or “skip” but more reflective surface have minimal impacts on ToF functionality.

<p align="center">
<img width="482" alt="image" src="https://github.com/user-attachments/assets/9dc675f9-eb77-4955-a919-71a500eb74a4" />
</p>

**Figure 7:** Left ToF test rig in CAD. Right Actual ToF test rig on our test bench. A motor spins a PVC pipe. An overhead ToF sensor (mounted underneath the green plate) detects the PVC pipe as it spins by. Code measures whether the ToF senses the PVC pipe at different motor speeds and ToF heights. 

Experiment results: We determined that at the robot's min speed, we needed 2 redundant ToFs to detect the branch accurately.

<p align="center">
<img width="252" alt="image" src="https://github.com/user-attachments/assets/a54fc3aa-0603-494e-980a-fdc1318ff947" />
</p>

**Table 1:** Experimental data from ToF test rig. We found that test rig speeds higher than 90 RPM caused a lot of sensor misses. 

## Vision Fused into Odometry

**Goal:** Our robot always knows where it is on the field by using odometry (based on drive motor encoders and Pigeon IMU) fused with vision updates from AprilTags. 

**Our Algorithm:** While we are enabled, we continually scan for AprilTags and fuse them to the odometry using a time-compensated Kalman filter. To remove outliers, we exclude any tag reading that is >1 meter away.  

**Benefits:**
* We can recover from being bumped or from wheel slip
* We can compensate for any drift in the wheel odometry.
* We are robust to an imprecise starting robot position.
* We are robust to minor swerve module mechanical issues. 

<p align="center">
<img width="318" alt="image" src="https://github.com/user-attachments/assets/3ca90208-cccc-4901-ba36-083e0f49492b" />
</p>

**Figure 8:**  Photo showing the location of the Limelight vision camera placement on the front side of our robot.

## Shuffleboard-based Autonomous Chooser

A shuffleboard-based autonomous chooser allows us to select which auto path the robot should follow. This eliminates the need to redeploy code to change our auto. This allows for quick last-minute auto strategy changes. 

## Appendix A Tof Testing Details:

We had many challenges with getting the motor to run at a given speed. The first thing we did was figure out the minimum speed of the jig by testing at what speed the motor would not be able to produce enough force to move the PVC pipe. We also had to read motor documentation and experiment with PID settings to get the motor to spin at specific speeds. 

We first wanted to see if sensing a moving pole was feasible because we worried the range of where the ToF sensed would be too inconsistent and would show false positives when we were not close enough to the reef to score. We found that it could be reasonably used for our purposes as the ToF consistently sensed the PVC pipe moving through it when it was under it. 

After this, we decided to create a more complicated setup so that we could change the distance of the ToF from the PVC pipe. With this set up, we first wanted to test to see if our PVC pipe being made of a different material from the reef would meaningfully impact our results. We were concerned that the reef being reflective would cause the light sent from the ToF to bounce around unpredictably and create a different result than what we tested with the PVC. We used black gaff tape as a matte option and reflective aluminum foil tape to test a reflective surface. We found the black gatt tape lead to the ToF “skipping” and not sensing the PVC pipe moving past it at all as the matte surface absorbed the light emitted by the ToF. More importantly for our purposes, the reflective tape had little effect on the effectiveness of the ToF and, in some tests, even showed to possibly be easier to detect than the PVC pipe alone. 

The next thing we wanted to test was the maximum speed the ToF could consistently sense accurately. We started at the minimum speed of the test jig and then went up in increments of 10 RPM until the test jig began skipping at a rate of higher than or equal to 1/40 passes. We found the fastest the test jig could handle objects was around 40 RPM or 0.48 mps. The issue was that the previous robot had a minimum speed of 0.6055 mps, so we suspected this would also not be a functional speed for our Reefscape robot. We decided that perhaps two ToFs working in tandem could solve this problem if placed next to each other as it was unlikely they would both skip simultaneously. We then changed the rig so that it could contain two ToF sensors. This new rig was then tested at various speeds, and we found it had a skipping rate lower than 1/80 at speeds less than 100 RPM or 1.2 mps. 

We then began testing the rig at different heights. We quickly found that the ToFs were slightly inaccurate. They tended to sense items as being about 20% farther away than they were and were variable in how far away they thought those things were. We found that height didn’t seem to cause more skipping within the length we were able to test on our test jig. The difficult part was that the ToF sensor range of error could not be set to sense the PVC while not also sensing the parts of the Jig beneath it. We decided it was unnecessary to test further height, though any farther would be a height at which the end effector wouldn't be able to score on the reef anyway.




