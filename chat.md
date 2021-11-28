# Chat

## Enabling
First, enable the feature in the main config.yml file

## Creating
In your chat.yml file, you have `default-format` for the first chat which will try to be used for players. More info in the Displaying part.
You then have the `chat-formats` section. This is where you define all your chat formats.
First, you have to specify the name of your chat format, so for example `default`:
```yml
chat-formats:
  default:
```
Then we add a `text` setting. This is what will be displayed in the chat.

### Text
```yml
    text: "{%tab_chatprefix% ||Prefix hover}{%tab_customchatname%||&cHP: #FF0000%player_health_rounded%\n&aMode: #00FF00%player_gamemode%||suggest: /msg %player_name%}{ %tab_chatsuffix%||Suffix hover}{&8»&r %msg%||%time%||Hey %player_name%}"
```
or in a more cleaner way:
```yml
    text: "{%tab_chatprefix% ||Prefix hover}
           {%tab_customchatname%||&cHP: #FF0000%player_health_rounded%\n&aMode: #00FF00%player_gamemode%||suggest: /msg %player_name%}
           { %tab_chatsuffix%||Suffix hover}.
           {&8»&r %msg%||%time%||Hey %player_name%}"
           # In this order:
           # prefix component 
           # name component
           # suffix component
           # msg component
```
In this setting, you can add multiple components (the {} part) which have each of them a text, a hover message, and a suggested msg / command / copy action / url. The Format is like this: {text||hover||click action}.  
the hover and click action are optional, you just need the text, so you can simply do like this {text}, or if you want hover as well but without click actions: {text||hover}.  
In the example above, the output in chat would be `<your chatprefix here><your name here><your chatsuffix here> » <your message>` and when you hover the chatprefix, you get `Prefix hover`, for the name, you get
```
HP: <your hearts>
Mode: <your gamemode>
```
and if someone clicks on the name, `/msg <the name of the clicked player>` will appear in his chat box, fox the suffix you will get `Suffix hover` when hovering it 


### Conditions
When you have multiple chat foramts, you can use conditions to define which players will have which format.
```yml
default-format: format2
chat-formats:
  format2:
    condition: "%health%>=15"
    if-condition-not-met: format1
    text: "..."
  format1:
    text: "..."
```
Here, the `format2` format is set in `default-format`, which means it will be checked first.
Its condition is `%health%>=15`, which means that if the player has than 7.5 hearts or more, he will use the format `format2`. If the condition isn't met, the chat format specified in `if-condition-not-met` is used, in this case, `format1`.

Example:
Tanguygab: %health% returns 20 -> Tanguygab uses `format2`
AgentSecret: %health% returns 5 -> AgentSecret uses `format1`