# flags

What does it do: Allows to check how many flags does particular user have

Requieres: Permission to `Manage Bans` or `Administrator`

Usage: `!flags <insert_user_here>`


Replace `<insert_user_here>` with either `all` which will list all users that are flagged if any and show the count **OR** with ***user ping*** for example `@user` or more recommended - ***user id*** which you can get if your account has developer options on and right click the user and copy their id in which case you will use command like this `!flags <insert_id_here>`


# modflags

What does it do: Allows to modify flags of selected user.

Requieres: Permission to `Manage Bans` or `Administrator`

Usage: `!modflags <user> <amount> <keyword_optional>`


Replace `<user>` with either ***user ping*** or ***user id***, replace `<amount>` with how you wanna modify the flags (for example 1 will add one flag count and -1 will remove one count). `<keyword_optional>` is well - optional. If you want to modify count for specific word then just say it and you'll be good to go


# clear

What does it do: Clears certain amount of messages on a channel

Requieres: Permission to `Manage Messages`

Usage: `!clear <amount>`


Replace `<amount>` with the number of messages you wanna delete for example `!clear 10`


# ping

What does it do: Returns ping. Can be good way to check if bot is online/responsive. If bot doesn't respond it means something is wrong.

Requieres: `None` - anyone can use it

Usage: `!ping`


# resetver

What does it do: Removes from every user the verified role and replaces old message in verification channel. Use it if you updated the rules.

Requieres: `Administrator`

Usage: `!resetver`


# status

What does it do: Is a new better alternative to ping command, which returns more detailed info about bot's status.

Requieres: `None`

Usage: `!status`


# reboot

What does it do: Restarts bot

Requieres: `Bot Manager` role - you can set the role's id in `conf.yml` at `roles/bot_manager_ID`

Usage: `!reboot`


# Special Commands

`confirm` - confirms the punishment for user on lockdown

`revoke` - revokes the punishment for user on lockdown