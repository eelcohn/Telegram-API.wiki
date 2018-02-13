You can set global flags for users and channels in your config file:
```
user:
j	join	Send notice to Telegram if user joins an IRC channel
l	leave	Send notice to Telegram if user leaves an IRC channel
v	voice	Send notice to Telegram if user says something on an IRC channel
c	change	Send notice to Telegram if user changes it's nickname on an IRC channel
k	kick	Send notice to Telegram if an user is kicked from an IRC channel
m	mode	Send notice to Telegram if the mode of an user on IRC channel is changed

channel:
i	invite	Send the Telegram chat invite link to IRC channels if a user joins
p	pinned	Send the pinned message for the Telegram chat to IRC channels if a user joins
t	topic	Send notice to Telegram if the topic of an IRC channel is changed
m	mode	Send notice to Telegram if the mode of an IRC channel is changed
s	sync	Set title/description of the Telegram group to the same topic of the corresponding IRC channel
w	welcome	Send a public welcome message to the Telegram group if a new user joins the group
W	welcome	Send a private welcome message to the new participant if a new user joins the group
```