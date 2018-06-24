<hr/>
<h1 align="center">
	Self-assignable Roles (SAR)
</h1>
<hr/>

### General 
Don't mind when available roles say `Cost: 0`. This is a planned feature but will take a looooong time before it releases. So just use it now like a regular SAR 

### Commands

| Command         | Alias                       | Parameter | Example          | Output                                                          | Permissions                                      |
|-----------------|-----------------------------|-----------|------------------|-----------------------------------------------------------------|--------------------------------------------------|
| `addsar`        | `asar`, `addrole`           | RoleName  | `$asar update`   | Adds the role to the list of self-assignable roles in the guild | Administrator permissions or the Sora-Admin role |
| `defaultrole`   | `drole`, `default`          | RoleName  | `$default pleb`  | Sets a default role for new members that join                   | Administrator permissions or the Sora-Admin role |
| `toggledefault` | `toggledef`                 | *none*    | `$toggledefault` | Toggles if the default role should be assigned or not           | Administrator permissions or the Sora-Admin role |
| `rmsar`         | `rsar`, `rmrole`, `delrole` | RoleName  | `$rmsar update`  | Removes a self-assignable role from the list                    | Administrator permissions or the Sora-Admin role |
| `iam`           | `sar`                       | RoleName  | `$iam update`    | Assigns a self-assignable role to you                           | *none*                                           |
| `iamnot`        | *none*                      | RoleName  | `$iamnot update` | Removes a self-assignable role from you if you have it          | *none*                                           |
| `sarlist`       | `getlist`, `sars`, `lsar`   | *none*    | `$lsar`          | Gives you the list of all self-assignable roles in the guild    | *none*                                           |