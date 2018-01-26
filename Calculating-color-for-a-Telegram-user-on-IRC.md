When a Telegram sends a message to IRC, the Telegram-API script can colorize Telegram names. Colors are described in the ::telegram::usercolors array, and are calculated by doing modulus 7 on the user_id. The [Telegram-desktop client](https://github.com/telegramdesktop/tdesktop/) uses the same method, so the colors should sort-of match.

The colors used in the Telegram-desktop are described as historyPeer1NameFg-historyPeer8NameFg in the [colors.palette](https://github.com/telegramdesktop/tdesktop/blob/dev/Telegram/Resources/colors.palette) file.

To match the HTML-colors described above with old-style IRC colors, the following translation is made:
```
HTML-color  IRC-color  Description
#c03d33     4          red
#4fad2d     3          green
#d09306     7          yellow
#168acd     10         blue
#8544d6     6          purple
#cd4073     13         pink
#2996ad     11         sea
#ce671b     5          orange
```

