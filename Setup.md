Step by step guide to setting up a HIP transfer.
# 1. Create Folder Structure
Ensure the [folder structure](https://github.com/lowfar/DataIntegrationForEcom/wiki/Folder-Structure-&-Files) is in place. If not create the necessary folders.
# 2. Get a Unique ProcessId
Insert a new row in the [Monitoring.Process](https://github.com/lowfar/DataIntegrationForEcom/wiki/Database-Objects) table and make a note of the unique ProcessId.
# 3. Create Configuration File
Create config file and  update the settings in the file. Fill in the settings with appropriate values
# 4. PowerShell Scripts
* Copy PowerShell scripts to the script folder.
* Rename RunTransfer.ps1 (Run<TRansferName>Transfer.ps1.
* Amend RunTransfer.ps1 to use the correct configFile

 