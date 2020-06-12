## Version 1.1.1: More pickles
### Bug Fixes:
- Xmls files can once again be outputted to pickle files

## Version 1.1.0: Restructured Release
### What's New:
- Changed the overlying architecture for the project
- Users can now easily add files to input folder for easy operations
- Output is saved to output folder, to separate raw data from parsed data
- Added log files to track changes made by program to files, as well as any errors that may have arised
### Bug Fixes:
- Fixed the issue with words with all caps not appearing in output files
### Known Issues:
- Program crashes when attempting to pickle xml files
- There are cases where Course IDs are now being incorrectly split (Ex: NURS -> NUR S)
### What's Next:
- Fixing of pickle files
- Ability to read in a folder of files at a time

## Version 1.0.0: Release
### Features
- Currently parses through txt files and xml files, correcting spaces
- Saves output to new files, leaving input files unchanged
- You can output xml files to pickle files, and read pickle files
### Known Issues:
- If a word that is in all caps is connected to an xml tag, it will not appear in the output file (Important for Course IDs)
### What's Next:
- Improvements to overall architecture for better quality of life



