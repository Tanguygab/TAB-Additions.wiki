this page is still being worked on (thank my browser who closed itself while I was almost finished and who didn't save anything of what I wrote ;-;)

# Layouts
## Enabling
First, enable the feature in the main config.yml file

## Creating
In your layout.yml file, you have `default-layout` for the first layout which will try to be displayed to players. More info in the [Displaying](#Displaying) part.  


## Displaying
To display layouts, you have set `default-layout` to the one you want to be displayed with the highest priority. Then set that layout's `if-condition-not-met` to the layout with the priority right below, and continue this same operation until you get to the last one.  
This is the exact same behavior as Scoreboards