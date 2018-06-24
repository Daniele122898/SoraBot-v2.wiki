<hr/>
<h1 align="center">
	Starboard
</h1>
<hr/>

### General 
Starboard now tracks the amount of stars a messages has received! This happens periodically and can take up to 10 seconds to update! You can now also set a MINIMUM required star amount before it gets posted.
**NOTE:** Sora ONLY accepts ⭐ reactions
### Commands

| Command       | Alias              | Parameter  | Example            | Output                                                                                               | Permissions                                                       |
|---------------|--------------------|------------|--------------------|------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| `starchannel` | `star`             | [#channel] | `$star #starboard` | Sets the channel as starboard channel. If no channel is mentioned it takes the one your currently in | Administrator or ManageChannels Permission or the Sora-Admin role |
| `starremove`  | `rmstar`, `starrm` | *none*     | `$rmstar`          | Removes the current starboard! No stars will be posted anymore                                       | Administrator or ManageChannels Permission or the Sora-Admin role |
| `starlimit`   | `starminimum`      | amount     | `$starminimum 2`   | Sets the MINIMUM amount of star reactions needed before it can get posted in the starboard!              | Administrator or ManageChannels Permission or the Sora-Admin role |