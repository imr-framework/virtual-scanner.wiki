### **T1/T2 mapping**

## Run in GUI
To run the registration page using the UI, please follow the instructions at https://bit.ly/2JicXTz

**To run (utest):**

**utest_T1_T2_mapping.py**:
* Pull the whole folder including dicom image data.
* Run utest_T1_T2_mapping.py, all data are pre set.
* Please refer to https://ws680.nist.gov/publication/get_pdf.cfm?pub_id=919826 for standard T1 and T2 values

**Code structure:**
* Directory: https://github.com/imr-framework/virtual-scanner/tree/ISMRM2019/virtualscanner/server/ana
* Calling script: NONE 
* Implementation scripts: T1_mapping.py T2_mapping.py
 
**Push History:**
* 03/19/2019: Bugs fixed for intensity changes of dicom images.
* 03/25/2019: Now input is dicom images that are normalized respect to the maximum of the whole series of images.
* 07/03/2019: Bugs fixed and speed improvements.

**Contact:**
1. Name: Enlin Qian
   * Email: eq2144@columbia.edu



### **ROI analysis**

**To run (utest):**

**utest_ROI_analysis_T1_T2.py**:
* Pull the whole folder including dicom image data.
* Open **utest_ROI_analysis_T1_T2.py**.
* The algorithm is a two step process. It first uses Hough transformation to give a rough estimation of all circle locations which may contain some false positives. Then it picks center of Sphere 1 as the anchor point. Based on a directional distance map between each center of spheres and Sphere 1, the centers of rest spheres can be calculated. The rotation between maps are calculated by the anchor point.
* This script reads in dicom image local map path, map type, fov, and map size (for scaling of the directional distance map)
* Please refer to https://ws680.nist.gov/publication/get_pdf.cfm?pub_id=919826 for standard T1 and T2 values

**Code structure:**
* Directory: https://github.com/imr-framework/virtual-scanner/tree/ISMRM2019/virtualscanner/server/ana
* Calling script: NONE 
* Implementation scripts: ROI_analysis.py
 
**Push History:**
* 04/02/2019 Version 0.0 
* 04/08/2019 Implement the two step ROI analysis algorithm for one map
* 04/09/2019 Fix some bugs and improve speed
* 07/03/2019 Fix bugs and add documentations 

**Contact:**
1. Name: Enlin Qian
   * Email: eq2144@columbia.edu