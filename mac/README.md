# Scripts

## TypeHUKPwd.applescript

Automates retrieving the HUK password from 1Password and entering in one of the HUK Citrix Windows:
* If Citrix Viewer is active, it asks whether to also type in the user name and then types it the password
* otherwise, if Citrix Workspace is active, it types the user name, password and jumps back to the one-time-code field.

Set `HUK_1PASSWORD_ITEM_NAME` to the ID of the 1Password item and `HUK_USERNAME` to the HUK user name in the environment that launches the script. This must be done in the file `~/.hukenv`, as follows:

```sh
export HUK_1PASSWORD_ITEM_NAME='My1PasswordItemID'
export HUK_USERNAME='MY_DA_USER_ID'
```
The 1Password item ID can be retrieved in the terminal via:
```sh
op item list  # | grep HUK # <-- in case the name of the item has HUK in it
```
