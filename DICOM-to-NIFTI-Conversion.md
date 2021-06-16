### DICOM to NIFTI Conversion Details:
(typically ~10 minutes per subject)

This step assumes the T1w, T2w, DTI DICOM data have been downloaded to the shared drive from Horos, and RS Pfiles have been downloaded, organized, and already converted into NIFTI files with [mux2nii](https://github.com/forbow-lab/neuro-raw-pipeline/wiki/GE-3T-EPI-Pfile-Conversion-(mux2nii)).

The following steps convert the DICOMS data in the `rawdata` folder into NIFTI format.

1. Open the terminal.
2. Navigate to the `_scripts` folder in /shared/uher/FORBOW_Brain/neuro_data/Biotic3T/
3. Drag the `0_convert_dcm2niix.sh` script into the terminal
  * alternatively, cd into the `_scripts` folder and type `0` and click **tab** to autocomplete
4. In terminal, after the script path, type subject IDs that need to be converted (space separated), for example `032_A 033_A 031_B`
5. Click **enter** to run script on specified subjects.

Check /shared/uher/FORBOW_Brain/neuro_data/Biotic3T/ for the subjects specified. There should be new folders with the subject IDs. In those folders you will find the `unprocessed` folder which has all the nifti files ready for preprocessing, and a `log` folder where preprocessing pipeline will log all the steps and spit out any errors.
