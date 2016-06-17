# Synposis
Transfers files using ROBOCOPY. The script is a wrapper for ROBOCOPY. The wrapper allows the setting of ROBOCOPY switches in a configuration file. The script extracts the properties from the configuration file and sets the source, destination and logging options for ROBOCOPY. SQL Sever Procedures are also executed to monitor the transfer of files.
# Author
Matthew Haigh, DBA Team, IT Operations
# Overview
Step by step description of what the script does
1. Set variables for configuration properties and those used in the creation of Log Files and values for monitoring
2. Load FileTransferFunctions.ps1
3. Call GetConfigProperty function to get Configuration file properties
4. Check that transfer is active, if not terminate execution

