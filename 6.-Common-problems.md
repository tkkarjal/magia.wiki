The master branch of MAGIA is not updated before it has been verified using the script `magia_dev_test`. This prevents releasing MAGIA versions that contain severe bugs. Despite this basic verification, it is possible that some bugs have not been caught. Please inform Tomi Karjalainen (tomi.karjalainen at aalto.fi) of such cases.

***

In Turku PET Centre, **by far the most common error source has been that the metadata have not been properly stored in AIVO**. For instructions how to specify the metadata in AIVO, please see https://github.com/tkkarjal/magia/wiki/Filling-in-the-metadata-to-AIVO.

***

**Missing MRI** It is quite common that when trying to MAGIA a study an error results because even if the PET data are properly stored and AIVO correctly specifies the corresponding MRI code, the MR image files themselves are still missing. If you know where the MRI are, you should copy them under Neurotiede/aivo/MRI and then try again. Otherwise, if you want to analyze the PET study without MRI, you should `aivo_set_info(image_id,'use_mri',0)`.