<hr/>
<h1 align="center">
	Tags
</h1>
<hr/>

### General 
Tags are now better then ever! They are EVEN SMARTER! If your tag has a link to an image or gif Sora will remove the link and replace it with an embedded version of the image makeing it look CLEAN. Tags can now also be created by posting the command as a comment to an attachment. Sora will dissolve the embed if you post multiple links in the tag so all can get embedded by Discord. If you dont want that, you can force Sora to use an embed with the -fe extension when creating a tag!

### Commands

| Command       | Alias                            | Parameter           | Example                       | Output                                                                                                | Permissions                          |
|---------------|----------------------------------|---------------------|-------------------------------|-------------------------------------------------------------------------------------------------------|--------------------------------------|
| `taglist`     | `tl`                             | *none*              | `$taglist`                    | Shows all the tags that exist in the guild                                                            | *none*                               |
| `restricttag` | `tagrestrict`, `trestrict`, `tr` | *none*              | `$restricttag`                | This will restrict tag creation and removal to Users that carry the Sora-Admin role or Administrators | Administrator or the Sora-Admin role |
| `createtag`   | `addtag`, `at`, `ct`             | tag name │tag value | `$ct cool tag │ is very cool` | Creates a new tag with the specified name and value.                                                  | *none* (if not restricted)           |
| `tag`         | `t`                              | Tag Name            | `$t cool tag`                 | Posts the value of the tag you mentioned                                                              | *none* (if not restricted)           |
| `removetag`   | `deletetag`, `dt`, `rt`          | Tag Name            | `$rt cool tag`                | Removes a tag. You can only remove it if you created it or you are an Admin                           |                                      |