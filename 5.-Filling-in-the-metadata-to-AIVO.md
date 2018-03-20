At Turku PET Centre the MAGIA pipeline is dependent on the AIVO database for metadata. This page instructs you to fill in the metadata to AIVO database so that MAGIA can read the information correctly. AIVO consists of three main tables: PET, MODEL, and MRI. The PET table contains a detailed description of the studies (e.g. tracer, frames, mri), the subjects (e.g. age, gender), the study labels (e.g. baseline, activation), as well as the status of the studies (e.g. whether it has been found or analysed). The MODEL table describes how the user wants to process a particular PET study. Most importantly, the model is specified there. The MRI table is similar to the PET table in that it is a description of the study. If you do not have MRI linked to your PET study, then you can forget about the MRI table.

MAGIA needs the following fields as input: tracer, frames, use_mri, mri_code, plasma, rc, dyn, dc, fwhm, weight, and dose. **Please use only lowercase letters.**

***

**tracer:** The tracer must be specified because the processing is dependent on the tracer.

Examples:
* [18f]fdg
* [11c]pib
* [11c]raclopride
* [18f]dopa

***

**frames:** The frames must be specified because otherwise the kinetics are impossible to model. The start and end times of the frames are given, with respect to injection time.

Examples:

* 0 1;1 2;2 3;3 6;6 9;9 12;12 15;15 21;21 27;27 33;33 39;39 45;45 51
* 60 90

***

**use_mri:** Binary variable determining whether individual ROIs are generated using FreeSurfer, and whether normalization is done with the help of MRI.

***

**mri_code:** The MRI ID corresponding the PET scan. The same MRI ID should exist in the table aivo.mri.

***

**plasma:** Binary variable determining whether processed plasma input is available (1) or not (0).

***

**rc:** Binary variable determining whether voxels with obvious nonspecific binding are excluded (1) or not (0) from ROIs. Only applies to reference region studies as nonspecific binding is impossible to quantify without a reference region.

***

**dyn:** Binary variable determining whether the study is dynamic (1) or static (0).

***

**dc:** Binary variable describing whether the data have already been decay-corrected to injection time (1) or not (0).

***

**fwhm:** The width of the Gaussian kernel that will smooth the parametric images, expressed in full width at half maximum.

***

**weight:** Weight of the subject in kilograms.

***

**dose:** Injected dose in MBq.