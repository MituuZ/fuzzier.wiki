Welcome to the fuzzier wiki!

Fuzzier is a simple plugin to allow "fuzzy" file search with the UI inspired by [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim).

![image](https://github.com/MituuZ/fuzzier/assets/55958056/bb487b82-4e87-4c04-a12e-f056a1f1b964)

If you are interested in plugin development you can check out my write-up about creating Fuzzier in [here](https://mituuz.com/content/fuzzier_development.html).

Does **not** support true fuzzy finding. All search characters must be present and in correct order in the file path, 
but do not need to be sequential.

The sorting is handled by scoring each file path based on the [match options](https://github.com/MituuZ/fuzzier/wiki/Settings#match-options).

Supports spaces in the search string, splitting the string and searching for both parts separately. 
e.g. parts do not need to be in the correct order, as long as both succeed on their own. 
This is useful for example when searching for a file with a non-unique name.

# Some tips
## Find a file with non-unique name
`build module` can be used to find the correct gradle build file for a certain module.

## Handle vim splitting nicely
By setting Fuzzier to [open files in a new tab](https://github.com/MituuZ/fuzzier/wiki/Settings#open-files-in-a-new-tab) and the editor to have a tab limit of 1 you can emulate a more authentic vim feeling.
Though this requires that your workflow does not use tabs.