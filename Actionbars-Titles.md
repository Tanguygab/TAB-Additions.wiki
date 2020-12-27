# Actionbars
## Enabling
First, enable the feature in the main config.yml file

## Creating
In your actionbars.yml file, you'll see this:
```yml
bars:
  welcome: "&2Welcome &a%player%&2!"
```
You can add as many bars that you want by simply adding a line and doing like the example.  
So if I where to add a `status` bar with `&6TPS: &r%tps% | &6Players: &r%online%` as text, I would just have to do that:
```yml
bars:
  welcome: "&2Welcome &a%player%&2!"
  status: "&6TPS: &r%tps% | &6Players: &r%online%"
```

## Displaying
Then you can use /tab+ actionbar status [player] and I (or the specified player) will receive the actionbar!  
You can also assign an `actionbar` property to a player or group in TAB's config and TAB-Additions will detect it to send it to the player on join!

***

# Titles
## Enabling
Enable the feature in the main config.yml file

## Creating
You will find this inside your `titles.yml` file:
```yml
titles:
  welcome:
    title: "&2Welcome &a%player%&2,"
    subtitle: "&2on &aplay.servername.com&2!"
    fadein: 5
    stay: 20
    fadeout: 5
```
In there, you can add a new title, and configure the text that will show. You can also show a subtitle with it and define for how long they will take to appear, stay, and disappear. Values are in ticks.

## Displaying
Then you can use /tab+ title status [player] and I (or the specified player) will receive the title!  
You can also assign an `title` property to a player or group in TAB's config and TAB-Additions will detect it to send it to the player on join!