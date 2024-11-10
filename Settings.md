![image](https://github.com/user-attachments/assets/25555f7f-a70c-401b-a957-2016166b479d "Fuzzier Settings in the editor")

# General settings

## File path exclusions
These exclusion only apply to Fuzzier and FuzzyMover. 
FuzzyVCS (version control search) only checks if the files are tracked.

You exclude files and file paths by adding them to the exclusion list.
No empty strings or comments are supported.

All files in the project begin with `/` at the start of the file path.

### Options for exclusions are as follows:
- Ends with
    - e.g. `*.log`
    - excludes all files that end with `.log`
- Starts with
    - e.g. `/build*`
    - excludes all files from the project root that start with `build`
    - excludes all files under folders that start with `build`
    - to exclude only folders do append `/` at the end. e.g. `/build/*`
- Contains
    - e.g. `ee`
    - excludes all files and folders that have the string `ee` in them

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

# Popup styling
Affects how the file list is shown on the search popup.

## Filename type
### File path only
Shows the full file path from project root.

> /src/main/file.kt

### Filename only
Shows only the filename.

> file.kt

### Filename with (path)
Shows the filename, three spaces and the file path in parenthesis.

> file.kt   (/src/main/file.kt)

### Filename with (path) styled
Shows the filename, two spaces and the file path styled with html. Filename is bold and file path is italic. 
This makes distinguishing the filename from the path much easier.

> <strong>file.kt</strong>  <i>(src/main/file.kt)</i>

Note! This is much more performance intensive than the other options, so it should not be used with a too large file list limit.

## Highlight filename in file list
When using Filename with (path) styled, you can optionally choose to highlight the matched part on the search popup. This does come with a performance cost.

## File list font size
Controls the font size used on the search popup.

## Preview font size
Controls the font size used on the preview of the search popup. If set to zero, uses the default font size of the editor.

## File list vertical spacing
Controls how much vertical space each row has on the search popup.

# Match settings
You can test the match options with live updating with the test bench (does not update in place). 
It shows each individual score for each file and you can tweak it as you like.

![image](https://github.com/MituuZ/fuzzier/assets/55958056/e75d103c-a5dc-41ea-b692-9dcf97bdea77 "Test bench showing the preview")

## Tolerance
Used to make the file search a bit more flexible. Tells how many wrong characters can be present before deciding that a file path cannot match the search string.

## Match characters multiple times
Counts occurrences of each unique character present in the search string.

e.g. search string "file" has 5 occurrences in "/dir/file"

This option can affect performance more than the others, as it requires full passes over the file paths.

## Single char
Set the multiplier for each individual character that was matched with "Match characters multiple times".

The final result is divided by 10 to avoid using floats and still get more precise control.

## Partial path match
Tells how much static score does a partial path match add. 
This can be used to prioritize filename matches or pointing to the correct package/directory with a space.

### Examples
- "file" matches "/dir/file"
- "dir" matches "/dir/file"
- "ext" matches "/dir/file.ext"

## Streak modifier
Note! The actual streak might not be the longest possible streak.

When checking that each character from the search string is present and ordered in the file path the longest streak is used to score the entry.

This is used to set the multiplier for the longest streak.

## Filename modifier
Search string is checked against each filename and the longest streak is used to score the entry.

This is used to set the multiplier for the filename streak. Thus enabling pushing only filename matches upper in the list.