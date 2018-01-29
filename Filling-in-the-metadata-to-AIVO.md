At Turku PET Centre the MAGIA pipeline is dependent on the AIVO database for metadata and files. This page instructs you to fill in the metadata to AIVO database so that MAGIA can read the information correctly. AIVO consists of three main tables: PET, MODEL, and MRI. The PET table contains a detailed description of the studies (e.g. tracer, frames, mri), the subjects (e.g. age, gender), the study labels (e.g. baseline, activation), as well as the status of the studies (e.g. whether it has been found or analysed). The MODEL table describes how the user wants to process a particular PET study. Most importantly, the model is specified there. The MRI table is similar to the PET table in that it is a description of the study. If you do not have MRI linked to your PET study, then you can forget about the MRI table.

The PET table contains the following columns:

* image_id
* ac
