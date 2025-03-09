# Vision fused into odometry
going to fix the images
<img align="right" width="20%" alt="tofs" src="https://github.com/user-attachments/assets/440985ea-2325-4af8-a246-fb082d880fbc" />
<img align="right" width="20%" alt="tofsScetchUp" src="https://cdn.discordapp.com/attachments/1199575781970554970/1347370540536692756/Screenshot_2025-03-06_164806.png?ex=67cb9419&is=67ca4299&hm=1811be840b188ff709767b7c301963c1be0cdccb0783210302c545424bc55ddc&" />


**Goal**: Our robot always knows where it is on the field by using odometry (based on drive motor encoders and Pigeon IMU) fused with vision updates from april tags. 

**Algorithm**: 
* Continuously scans April tags while on
* Exclude any tag reading that is >1 meter away

**Benefits**:
* We can recover from being bumped or from wheel slip
* We can compensate for any drift in the wheel odometry.
* We are robust to an imprecise starting robot position.
* We are robust to minor swerve module mechanical issues. 

# Vision-seeded starting position:

**Goal**: Determine starting position without initial yaw information.

**Challenges**:
* Ambiguity in April tag detection.
* Distance estimates are more accurate than yaw estimates.

**Algorithm**:
* While disabled, read April tag to record yaw.
* Use the median of multiple yaw estimates to seed detection.
* Combine x,y coordinates with median yaw for starting pose.

**Benefits**: 
* Allows flexible starting positions on the field.

# Combined Vision and ToF for Reef Branch Detection

* **Goal**: Accurately align with reef branches for scoring.

* **Problem**: Vision alone lacks precision (+2-3 inches).

* **Solution**: Use vision for initial alignment, then switch to a Time-of-Flight (ToF) sensor for precise detection.

**Algorithm**:
* Driver positions the robot within visual range of the reef tag.
* Automation takes over for precise alignment using vision and ToF.

**Testing**:
* Built a test rig to evaluate ToF accuracy at various speeds and materials.
* Findings showed the need for two ToF sensors to ensure reliability at higher speeds.

# Automated Coral Handoff
**Mechanism**: Two redundant sensors detect coral presence, automatically feeding it into the end effector when conditions are met.

**Outcome**: Reduces human error during coral feeding.

# Shuffleboard-Based Autonomous Chooser
**Functionality**: Enables quick selection of autonomous paths without redeploying code, allowing for last-minute strategy changes.

## Citation:
- https://github.com/FIRST1778/Documentation/wiki/Freezy-Drive-2017
- https://docs.google.com/document/d/1r8RZCIm9oAW5cHPcgUnq3qsXemqGFiHNbhcKkQRrx14/edit?usp=sharing