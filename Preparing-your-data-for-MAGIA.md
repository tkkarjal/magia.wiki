MAGIA assumes that the raw image data are stored following a simple standardized folder structure. Trying to MAGIA improperly stored studies will result in an error, so please read the following instructions carefully.

***

Each study must be stored under a folder whose name defines a unique study code. This folder must contain a subfolder named PET. The PET folder must contain a subfolder dcm, ecat, or nii, depending on the format of your raw data. The raw data must be copied to this folder. Only 4D NIFTIs are supported. If your raw data is in NIFTI format, you must also correctly specify the filename. For an example study code ex101, the correct filename would be pet_ex101.nii. You do not have to worry about the filenames for ecat or dcm files.

Each study folder must be stored under the main data directory, which in Turku PET Centre is /scratch/shared/megapet/PET. Thus, the main data directory will end up containing folders such as

* /scratch/shared/megapet/PET/ex101
* /scratch/shared/megapet/PET/ex102
* /scratch/shared/megapet/PET/ex103
* /scratch/shared/megapet/PET/ex104

MAGIA processing will be done in these folders, after which the results are stored under your main archive directory. In Turku PET Centre, the main archive directory is on S-disk's Neurotiede/aivo/archive. After archiving, only the raw data are stored in the main data directory.