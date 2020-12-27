# Features
Status:
:green_circle: Done
:yellow_circle: Missing things/Bugs
:red_circle: Not available yet/very WIP

Oh and also, if you use the addon, react with the numbers of the features you use :slight_smile:

## 🟢 Hide/Show/Toggle nametags
`Description:` Hide, show, or toggle a player's nametag  
`Usage:` `/tab+ tags hide/show/toggle <player>`

## 🟢 Hide nametags on sneak
`Description:` If you enable that feature, your nametag will be hidden once you sneak.  
`Usage:` Set `features.hide-nametag-on-sneak: true` in your config

## 🟢 Titles
`Description:` Send a custom title to a player!  
`Usage:` Set `features.titles: true` in your config then use `/tab+ title <title> [player]`  
`Note:` You can add a `title` property to players within your TAB config to display the specified title on join.

## 🟢 Actionbars
`Description:` Send a custom actionbar to a player!  
`Usage:` Set `features.actionbars: true` in your config then use `/tab+ actionbar <bar> [player]`  
`Note:` You can add a `actionbar` property to players within your TAB config to display the specified actionbar on join.

## 🔴 Chat
`Description:` Customize your players' chat messages !  
`Usage:` Set `features.chat: true` in your config.  
`NOTE:` This feature is extremely WIP, I barely worked on it yet, if you wish to use it anyways, be aware that you can only change the text of the _OTHER_ format in your file for the moment

## 🟡 Placeholders
`Description` Register placeholders for PlaceholderAPI  
`Usage:` %tabadditions_tag_visible% (returns yes/no if nametag is visible or not)

## 🟡 Organized Playerlist/Layout
`Description:` Adds fake players in your tablist which you can customize with custom text and heads!  
`Usage:` Set `features.layout: true` in your config then start configuring your layouts.yml file! [More info](layouts)  
`Note:` This feature is only available if the premium version of TAB is loaded, it won't work otherwise. I chose to do that because NEZ also wanted to do it but for premium users, and I think he deserves to be supported like he provide support for you =)

## 🟢 Nametag In Range
`Description:` Define the amount of blocks needed to show players' nametags.  
`Usage:` Set `features.nametag-in-range: #` in your config with # being a number.  
`Note:` Set to 0 to disable the feature.
