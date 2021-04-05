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
Then we add a `components` section. This is what will be displayed in the chat.

### Components
```yml
    components:
      prefix:
        text: '%tab_chatprefix% '
        hover:
        - Prefix hover
      name:
        text: '%tab_customchatname%'
        hover:
        - '&cHP: #FF0000%player_health_rounded%'
        - '&aMode: #00FF00%player_gamemode%'
        suggest: '/msg %player_name% '
      suffix:
        text: ' %tab_chatsuffix%'
        hover:
        - Suffix hover
      msg:
        text: '&8»&r %msg%'
        hover:
        - '%time%'
        suggest: Hey %player_name%
```
In this section, you can add multiple components which have each of them a text, a hover message, and a suggested msg/command.  
the hover and suggest properties are optional, you just need the text.
In the example above, the output in chat would be `<your chatprefix here><your name here><your chatsuffix here> » <your message>` and when you hover the chatprefix, you get `Prefix hover`, for the name, you get ```
HP: <your hearts>
Mode: <your gamemode>
``` 
and if someone clicks on the name, `/msg <the name of the clicked player>` will appear in his chat box, fox the suffix you will get `Suffix hover` when hovering it 