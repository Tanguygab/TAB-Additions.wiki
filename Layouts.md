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
In game, you will have 4 columns and 20 lines which means that in your shape, you must have 20 lines with 4 words. you can't have more, and you can't have less.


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
To display layouts, you have set `default-layout` to the one you want to be displayed with the highest priority.  
Then define a `condition: <conditionFromPremiumConfig>` and set that layout's `if-condition-not-met` to the layout with the priority right below, and continue this same operation until you get to the last one.  
This is the exact same behavior as Scoreboards

## Custom Heads
### MineSkin
BTLP's balance.png: `510604280`  
BTLP's clock.png: `2053951237`  
BTLP's server.png: `604037953`  
BTLP's ping.png: `796704708`  
BTLP's players.png: `1160612233`  
BTLP's rank.png: `527763880`  
Aqua: `1749359849`  
Black: `1551047136`  
Blue: `1870064311`  
Dark Aqua: `1893783461`  
Dark Blue: `899643609`  
Dark Gray: `383747683`  
Dark Green: `588254656`  
Dark Purple: `2061328517`  
Dark Red: `924139093`  
Gold: `1074335506`  
Gray: `745109047`  
Green: `224445819`  
Pink: `1818936290`  
Red: `1160568696`  
White: `1105851698`  
Yellow: `1307755006`  

## Yes, I know, I should finish this wiki ;-;
```yml
layout-characters:
  - "❤"
  - "⭐"
  - "⇮"
  - "❀"
  - "⚔"
  - "⛏"
  - "⤜►"
  - "»"
  - "«"
  - "♠"
  - "▶"
  - "●"
  - "❖"
  - "▉"
  - "▲"
  - "▼"
  - "✯"
  - "✦"
  - "☠"
  - "☢"
  - "⚀"
  - "⚁"
  - "⚂"
  - "⚃"
  - "⚄"
  - "⚅"
  - "➊"
  - "➋"
  - "➌"
  - "➍"
  - "➎"
  - "➏"
  - "➐"
  - "➑"
  - "➒"
  - "➓"
  - "☼"
  - "☁"
  - "☀"
  - "✎"
  - "☒"
  - "☐"
  - "☑"
  - "⋙"
  - "⋘"
  - "✉"
  - "©"
```