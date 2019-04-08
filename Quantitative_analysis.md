### **T1/T2 mapping**

**To run (utest):**

**utest_quant_analysis_T1_T2.py**:
* Pull the whole folder including dicom image data.
* Open **utest_quant_analysis_T1_T2.py**, change **dicom_file_path** to local dicom image data folder. Please do not change image file names. 
* TI, TR and TE values are pre-set and are the same parameters used for experiments from which dicom images were generated. 
* This script reads in dicom image local file path, TI and TR values for T1 mappings, TE and TR values for T2 mappings, and output T1 map or T2 map. 
* Please refer to https://ws680.nist.gov/publication/get_pdf.cfm?pub_id=919826 for standard T1 and T2 values

**Code structure:**
* Directory: https://github.com/imr-framework/Virtual-Scanner/tree/ISMRM2019/src/server/quant_analysis
* Calling script: NONE 
* Implementation scripts: T1_mapping.py T2_mapping.py
 
**Push History:**
* 03/19/2019: Bugs fixed for intensity changes of dicom images
* 03/25/2019: Now input is dicom images that are normalized respect to the maximum of the whole series of images.

**Contact:**
1. Name: Enlin Qian
   * Email: eq2144@columbia.edu