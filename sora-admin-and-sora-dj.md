<hr/>
<h1 align="center">
	Sora-Admin and Sora-DJ
</h1>
<hr/>

### General 
Sora-Admin have FULL access to all features of Sora – even if they are restricted to permissions. Only VERY FEW commands are restricted to Administrators only! So handle this with care.
Sora-DJ is used if users spam music commands, or misuse it. You can assign users this role so they can use the Music bot correctly, while others without the role can't do anything. 
The Sora-DJ role gives NO permissions besides usage of the Music Bot.

**BOTH** of these roles should be used on bigger servers to reduce possibility of spamming and more!

### Commands

| Command       | Alias                          | Parameter | Example       | Output                                                                                                                                                                                          | Permissions                                  |
|---------------|--------------------------------|-----------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|
| `createAdmin` | `ca`, `createsoraadmin`, `csa` | *none*    | `$csa`        | Creates the Sora-Admin role for you with no permissions. Its just an empty role you can assign to users that you want to have full access to Sora                                              | Administrator Permissions                    |
| `restrictdj`  | `forcedj`, `djonly`            | *none*    | `$restrictdj` | Will restrict 95% of Music bot usage to users carrying that role. If it doesn't exist sora will create the role with no perms (empty role).  This is a **toggle** so you can turn it on and off | Administrator Permissions or Sora-Admin Role |