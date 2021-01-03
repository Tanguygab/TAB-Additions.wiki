this page is still being worked on (thank my browser who closed itself while I was almost finished and who didn't save anything of what I wrote ;-;)

# Layouts
## Enabling
First, enable the feature in the main config.yml file

## Creating
In your layouts.yml file, you'll see this:
```yml
default-layout: "default"

layouts:
    default:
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
        - '- Players Staff -'
        - '&m &m &m &m'
      slots:
        "-":
          type: "TEXT"
          icon: mineskin:1652325627
          text: ""
        "&m":
          type: "TEXT"
          icon: mineskin:1652325627
          text: "&8&m                  "
        Welcome:
          type: TEXT
          icon: player-head:Tanguygab
          text: "%animation:Welcome%"
        PlayerName:
          type: TEXT
          icon: player-head:%player%
          text: "#00FF00%player%"
        PlayersText:
          type: TEXT
          text: "&6Players:"
          icon: mineskin:1652325627
        StaffText:
          type: TEXT
          icon: mineskin:1652325627
          text: "&6Staff:"
        Players:
          type: PLAYERS
          text: "%tab_tabprefix%%tab_customtabname%%tab_tabsuffix%"
          condition: "!staff"
          vertical: true
        Staff:
          type: PLAYERS
          text: "%tab_tabprefix%%tab_customtabname%%tab_tabsuffix%"
          condition: "staff"
          vertical: true
```
In the default example page


## Displaying

