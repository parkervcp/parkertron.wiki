# Configs

## develop only
parkertron supports yaml primarily but also supports json.

# Example
An example config will be generated when you start the bot with no config files.

For your convenience I have this example config here.

parkertron.yml
```yaml
services: ## currently the only real service is the discord service.
    - "discord"
    # - "irc"
    # - "slack"
log:
    level: debug
    location: logs/
parsing:
    max: 5 ## max number of files to parse (bin/image/attachment)
    response:
        - "There were too many logs to read @&user&. Please post 5 or less."
    reaction:
        - ""
    allow_ip: false
```

discord bot example
```yaml
config:
  token: "Get a token"
  game: "Half Life 3 Alpha"
  dm_response:
    response:
    - "Please message me in the main server channels"
    reaction:
    - "🍩"
```