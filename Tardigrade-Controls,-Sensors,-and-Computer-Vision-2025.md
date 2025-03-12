Note: This document can be found at https://tinyurl.com/4682Controls2025 or [docs.google](https://docs.google.com/document/d/1r8RZCIm9oAW5cHPcgUnq3qsXemqGFiHNbhcKkQRrx14/edit?usp=sharing)

## Combined Vision and ToF for Reef Branch Detection 

<img align="right" width="20%" alt="image" src="https://github.com/user-attachments/assets/c32188f8-4448-44f3-a9ab-0fc20bb8c7c6" />

**Goal:** Quickly and accurately align with the reef branch for scoring coral. 
 
**Problem:** Vision alone was not accurate enough to align with the branch. Our end effector needs to be aligned within ± 1.25 inches, but our vision was accurate to approximately ± 2.5 inches. 

**Solution:** Use vision to get close to the branch and then switch to using the more accurate Time of Flight (ToF) sensor to detect the reef branch more accurately. 


