The standard [Eggdrop docker container](https://hub.docker.com/_/eggdrop/) hasn't got curl and jq installed. In order to use the Telegram-API script inside a Eggdrop Docker container you'll need to manually add curl and jq. To do this, open a bash command prompt inside docker and execute:

```$ apk update && apk add curl jq```