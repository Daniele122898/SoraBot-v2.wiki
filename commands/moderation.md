<hr/>
<h1 align="center">
	Moderation
</h1>
<hr/>

### General 
This system has been greatly overhauled. Please notify me of any bugs [in this guild](https://discordapp.com/invite/Pah4yj5).

If the punishlogs aren't set up, nothing will be saved and logged. The reason also won't be added to the official Discord reason. So, please set one up!

### Commands

| Command        | Alias                                           | Parameter      | Example                          | Output                                                                                                                                  | Permissions                                                                                  |
|----------------|-------------------------------------------------|----------------|----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| `ban`          | *none*                                          | @User [reason] | `$ban @Serenity Spammed alot`    | Bans the user and logs it.                                                                                                              | Administrator or Ban permissions or the Sora-Admin Role                                      |
| `kick`         | *none*                                          | @User [reason] | `$kick @Serenity Spammed alot`   | Kicks the user and logs it                                                                                                              | Administrator or Kick permissions or the Sora-Admin Role                                     |
| `warn`         | *none*                                          | @User [reason] | `$warn @Serenity stop spamming!` | Warns the user and logs it                                                                                                              | Administrator, ban or kick permissions or the Sora-Admin Role                                |
| `cases`        | `listcases`                                     | @User          | `$cases @Serenity`               | Lists all cases a user has been the focus of                                                                                            | Administrator, ban or kick permissions or the Sora-Admin Role                                |
| `rmwarn`       | `removewarning`, `rmwarning`                    | @User WarnNr   | `$rmwarn @Serenity 2`            | Removes the warning with the specified number of the user. Check the number by looking at his cases                                     | Administrator, ban or kick permissions or the Sora-Admin Role                                |
| `rmallwarn`    | `removeallwarnings`, `rmallwarnings`, `rmwarns` | @User          | `$rmwarns @Serenity`             | Removes ALL the warnings of the user                                                                                                    | Administrator, ban or kick permissions or the Sora-Admin Role                                |
| `purge`        | `prune`                                         | Amount         | `$purge 100`                     | Removes specified amount of messages in the channel. Max is 500 and Bots aren't allowed to remove messages that are older than 2 weeks. | Manage Messages permissions or the Sora-Admin Role                                           |
| `pardon`       | *none*                                          | @User          | `$pardon @Serenity`              | Removes ALL the cases the user was part of! Bans, Kicks, Warnings etc                                                                   | Administrator or Ban permissions or the Sora-Admin Role                                      |
| `reason`       | *none*                                          | CaseNr Reason  | `$reason 10 He spammed alot`     | Updates a reason of a case where you either were the mod, or it wasn't claimed yet. Just follow what the logs tell you to do.           | Has to be your Mod action OR your permissions must be as high as the action that was logged! |
| `punishlogs`   | `punish`, `logs`, `setlogs`, `setpunish`        | [#channel]     | `$logs #logs`                    | Sets a channel as the punishlogs channel. If no channel is mentioned it will use the one the command was issued in                      | Administrator permissions or the Sora-Admin Role                                             |
| `rmpunishlogs` | `rmpunish`, `rmlogs`                            | *none*         | `$rmlogs`                        | Removes the current punish logs channel and thus will prevent any further logging and saving!                                           | Administrator permissions or the Sora-Admin Role                                             |