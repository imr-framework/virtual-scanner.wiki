T1/T2 mapping of images acquired using IRSE/SE sequences and ROI analysis of ISMRM/NIST phantom. 

## Run in GUI
To run the analyze page using the UI, please follow the instructions at https://bit.ly/2XDFNlw.

You can also use this form to give feedback.

## Run with Python scripts
### **T1/T2 mapping**
**To run (utest):**

`utest_T1_T2_mapping.py`

* Pull the whole folder including dicom image data.
* Run utest_T1_T2_mapping.py, all data are pre set.
* Please refer to https://ws680.nist.gov/publication/get_pdf.cfm?pub_id=919826 for standard T1 and T2 values

**Code structure:**
* Directory: https://github.com/imr-framework/virtual-scanner/tree/ISMRM2019/virtualscanner/server/ana
* Calling script: NONE 
* Implementation scripts: T1_mapping.py T2_mapping.py


### **ROI analysis**

**To run (utest):**

`utest_ROI_analysis_T1_T2.py`

* Pull the whole folder including dicom image data.
* Open **utest_ROI_analysis_T1_T2.py**.
* The algorithm is a two step process. It first uses Hough transformation to give a rough estimation of all circle locations which may contain some false positives. Then it picks center of Sphere 1 as the anchor point. Based on a vector map between each center of spheres and Sphere 1, the centers of rest spheres can be calculated. The rotation between maps are calculated by the anchor point.
* This script reads in dicom image local map path, map type, fov, and map size (for scaling of the directional distance map)
* Please refer to https://ws680.nist.gov/publication/get_pdf.cfm?pub_id=919826 for standard T1 and T2 values

**Code structure:**
* Directory: https://github.com/imr-framework/virtual-scanner/tree/ISMRM2019/virtualscanner/server/ana
* Calling script: NONE 
* Implementation scripts: ROI_analysis.py
 