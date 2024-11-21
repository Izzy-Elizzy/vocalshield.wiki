**Authors:** Joshua Dowell, Durel E. Hairston

# Output File Management

This section provides instructions on how VocalShield handles processed audio files and offers tips for managing the output directory effectively.

## Overview

When users upload and process audio files with VocalShield, the processed files are automatically saved in the specified output directory. This allows users to easily locate, organize, and manage their modified audio files.

## Managing Output Files

### 1. Output Directory Structure
	
•	The processed audio files are saved in the processed_audio directory by default. Within this directory, files are organized by their original folder structure to maintain organization.
	
•	Each processed file will be saved with a modified filename that reflects the applied processing, such as adding “_processed” to the original filename. For example, if the input file is named audio_sample.wav, the processed file will appear as audio_sample_processed.wav in the output directory.

### 2. Locating Processed Files
	
•	You can locate processed files by navigating to the processed_audio directory in the VocalShield project folder. Files retain the sub-directory structure from the input folder (e.g., if files are organized by genre or speaker, this organization will be mirrored in the output).
	
•	Use file management software (e.g., Finder on macOS or File Explorer on Windows) to sort and search for specific files based on their name or creation date.
	
### 3. Organizing Processed Files
	
•	For easier organization, you may wish to move or rename files within the processed_audio folder after they’re processed. Consider creating subfolders for different projects or clients, or organizing files by date.
	
•	If you anticipate reprocessing the same files, you may want to create a backup of the output directory to avoid overwriting previous modifications.

### 4. Deleting Unneeded Files
	
•	As processed files accumulate, you may want to periodically delete files you no longer need. This will free up storage space and keep the output directory manageable.
	
•	Before deleting, ensure you’ve saved or backed up any files that may be needed for future reference or comparison.
	
### 5. File Format and Compatibility
	
•	VocalShield supports exporting processed files in popular formats such as .wav or .mp3. Choose the format that best suits your needs and compatibility with other software.
	
•	If you need to convert files to another format, you can use additional audio editing software or utilities.

