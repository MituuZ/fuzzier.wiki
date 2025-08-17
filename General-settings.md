![image](https://github.com/user-attachments/assets/80d3ab28-121d-421f-8433-80269dcca473 "Fuzzier Global Settings in the editor")

- [[Popup Styling]]
- [[Match Settings]]

# General settings

## Open files in a new tab
When selecting a file open the file in a new tab.

Default functionality closes the current file first and then opens the selected file in a new tab.

## Show recent files on start
You can choose to pre-populate the file list with recent files when opening a search popup. The results are sorted with the latest file on top and the amount is limited by [File List Limit](#file-list-limit)

### Recent project files
Shows only recently open files that are included in the current project.

### None
Show an empty list when opening the popup.

## Prioritize shorted dir paths
When using FuzzyMover prioritize shorter file paths.

Modifies the fuzzy scores based on the length of the file path.

## Debounce period
Controls how long it takes to start the search process after the search field is modified.

This can be used to reduce processing time and avoid the file list updating too frequently.

## File list limit
Controls how many files are shown simultaneously in the search popup.

Nobody needs to have a list of 10k files at once. (I think)

## Fuzzy Grep: Preview entire file

Toggles whether Fuzzy Grep preview loads the entire file or only a slice around the match.

Full file preview supports full editor syntax highlighting.

Tested with a 30k line file, where the difference was around 40 ms for me, so probably only necessary for large files.