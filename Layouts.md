this page is still being worked on (thank my browser who closed itself while I was almost finished and who didn't save anything of what I wrote ;-;)

# Layouts
## Enabling
First, enable the feature in the main config.yml file

## Creating
In your layout.yml file, you have `default-layout` for the first layout which will try to be displayed to players. More info in the [Displaying](#Displaying) part.  
You then have the `layouts` section. This is where you define all your layouts.  
First, you have to specify the name of your layout, so for example `default`:
```yml
layouts:
  default:
```
Then we add a shape and a slots section.
The shape section is how you display your slots, and slots section is where you define those slots.

### Shape
```yml
    shape:
      - '- Welcome PlayerName -'
      - '&m &m &m &m'
      - '- PlayersText StaffText -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '- Players Staff -'
      - '&m &m &m &m'
```
To display a slot, you put it in the shape, at the position you want.
You can specify multiple times the same slot as you can see above.
In game, you will have 4 columns and 20 lines. you can't have more, and you can't have less. 


### Tips
If you don't want an empty slot, just create one with nothing as text and `mineskin:1753261242` as icon (so it shows a gray head). Default config already has one:
```yml
    slots:
      '-':7
        type: TEXT7
        icon: mineskin:17532612427
        text: ''
```
Then use - in your shape where you don't want any text.

## Displaying
To display layouts, you have set `default-layout` to the one you want to be displayed with the highest priority. Then set that layout's `if-condition-not-met` to the layout with the priority right below, and continue this same operation until you get to the last one.  
This is the exact same behavior as Scoreboards