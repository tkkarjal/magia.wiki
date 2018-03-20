MAGIA assumes that the raw image data are stored following a simple standardized folder structure. Trying to MAGIA improperly stored studies will result in an error, so please read the following instructions carefully.

***

## PET

Each brain PET study must be stored under a folder whose name defines a unique study code. This folder must contain a subfolder named PET. The PET folder must contain a subfolder dcm, ecat, or nii, depending on the format of your raw data. The raw data must be copied to this folder. Only 4D NIFTIs are supported. If your raw data is in NIFTI format, you must also correctly specify the filename. For an example study code ex101, the correct filename would be pet_ex101.nii. You do not have to worry about the filenames for ecat or dcm files.

Each study folder must be stored under the main PET data directory, which in Turku PET Centre is /scratch/shared/megapet/PET. Thus, the main PET data directory will end up containing folders such as

* /scratch/shared/megapet/PET/ex101
* /scratch/shared/megapet/PET/ex102
* /scratch/shared/megapet/PET/ex103
* /scratch/shared/megapet/PET/ex104

MAGIA processing will be done in these folders, after which the results are stored under your main archive directory. In Turku PET Centre, the main archive directory is on S-disk's Neurotiede/aivo/archive. After archiving, only the raw data are stored in the main PET data directory.

In Turku PET Centre, the study id is equal to the (lowercase) AC number of the study for new studies. For older studies that may or may not have an AC number, the (lowercase) study code (e.g. ua4563) is used instead. Note that leading zeros are trimmed from the study code. For example, a study code a00214 should be written as a214.

## MRI

The MRI data (T1-weighted images) are stored under a different folder. This is because often the same individual has been scanned with PET several times, and the same MRI can be used in all of these studies. **The MRI data must be stored in dcm format.**

The MRIs also need their own study codes. However, it does not matter if the MRI and PET study codes overlap because they are stored under different folders. The important thing is that you can link the MRI and PET images easily. The MRI-specific folders must contain a subfolder T1, under which the dicoms must be copied.

In Turku PET Centre, the MRIs are stored under S-disk's Neurotiede/aivo/MRI. Lowercase AC numbers are used as MRI IDs.

Example:

Neurotiede/aivo/MRI/1894894/T1