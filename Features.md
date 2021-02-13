# Features
All features available in the plugin! Note that some aren't available on Bungee, such as the Hide nametags on Sneak and Nametag In Range features.  
Status:  
* :green_circle: Done  
* :yellow_circle: Missing things/Bugs  
* :red_circle: Not available yet/very WIP

You can also check their status on [my Trello board](https://trello.com/b/D1wEzwuu)!

## :green_circle: Hide/Show/Toggle nametags
`Description:` Hide, show, or toggle a player's nametag  
`Usage:` `/tab+ tags hide/show/toggle <player>`

## :green_circle: Hide nametags on sneak
`Description:` If you enable that feature, your nametag will be hidden once you sneak.  
`Usage:` Set `features.hide-nametag-on-sneak: true` in your config  
`Note:` **Bukkit only**

## :green_circle: Titles
`Description:` Send a custom title to a player!  
`Usage:` Set `features.titles: true` in your config then use `/tab+ title <title> [player]`  
`Note:` You can add a `title` property to players within your TAB config to display the specified title on join.

## :green_circle: Actionbars
`Description:` Send a custom actionbar to a player!  
`Usage:` Set `features.actionbars: true` in your config then use `/tab+ actionbar <bar> [player]`  
`Note:` You can add a `actionbar` property to players within your TAB config to display the specified actionbar on join.

## :red_circle: Chat
`Description:` Customize your players' chat messages !  
`Usage:` Set `features.chat: true` in your config.  
`NOTE:` This feature is extremely WIP, I barely worked on it yet, if you wish to use it anyways, be aware that you can only change the text of the _OTHER_ format in your file for the moment

## :green_circle: Placeholders
`Description` Register placeholders for PlaceholderAPI  
`Usage:` %tabadditions_tag_visible% (returns yes/no if nametag is visible or not)

## :green_circle: Organized Playerlist/Layout
`Description:` Adds fake players in your tablist which you can customize with custom text and heads!  
`Usage:` Set `features.layout: true` in your config then start configuring your layouts.yml file! [More info](layouts)  
`Note:` This feature is only available if the premium version of TAB is loaded, it won't work otherwise. I chose to do that because NEZ also wanted to do it but for premium users, and I think he deserves to be supported like he provide support for you =)

## :green_circle: Nametag In Range
`Description:` Define the amount of blocks needed to show players' nametags.  
`Usage:` Set `features.nametag-in-range: #` in your config with # being a number.  
`Note 1:` Set to 0 to disable the feature.  
`Note 2:` **Bukkit only**

## :yellow_circle: Tablist Names Radius
`Description:` Define the amount of blocks needed to show players' names in tablist.  
`Usage:` Set `features.tablist-names-radius: #` in your config with # being a number.  
`Note 1:` Set to 0 to disable the feature.  
`Note 2:` You can't set a radius below 100 blocks  
`Note 3:` **Bukkit only**  
`Note 4:` **This feature is still a bit buggy and may make players entirely hidden!**

## :green_circle: Real Fake Players
`Description:` You can add fake players in the tablist. You can define the fake player's display name, latency (ping bar), skin, prefix, suffix and group. The group will be used to take the tabprefix and tabsuffix from TAB's config and apply them to the fakeplayer
`Note 1:` If you define a prefix and suffix to the fake player, they will override the properties taken from the group.
`Note 2:` This feature isn't compatible with the Layout feature

## :green_circle: TAB's PAPI placeholders on Bungee
Usage: Install TAB and TAB-Additions on BungeeCord, then put the modified version of the BukkitBridge on your Spigot servers (you can find it in the files of the 1.4.3 release of my addon) then you can use %btab_...%
Note: Obviously, as there is no Unlimited Nametag Mode on Bungee yet, %btab_ntpreview% will always return Disabled
