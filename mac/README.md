# Scripts

## TypeHUKPwd.applescript

Automates retrieving the HUK password from 1Password and entering in one of the HUK Citrix Windows:
* If Citrix Viewer is active, it asks whether to also type in the user name and then types it the password
* otherwise, if Citrix Workspace is active, it types the user name, password and jumps back to the one-time-code field.

### Setup

Before you can do the magic you must do the steps below.

#### 1. Environment
Set `HUK_1PASSWORD_ITEM_NAME` to the ID of the 1Password item and `HUK_USERNAME` to the HUK user name in the environment that launches the script. This must be done in the file `~/.hukenv`, as follows:

```sh
export HUK_1PASSWORD_ITEM_NAME='My1PasswordItemID'
export HUK_USERNAME='MY_DA_USER_ID'
```
The 1Password item ID can be retrieved in the terminal via:
```sh
op item list  # | grep HUK # <-- in case the name of the item has HUK in it
```

#### 2. Shortcut
Start the `Shortcuts` App on your Mac.
 * Create a new shortcut, edit it (right-click → `Edit`) and choose `Run AppleScript` from the search menu on the right.
 * Replace the stub in the script with the contents of the `TypeHUKPwd.applescript` file.
 * Rename the script (right-click → `Rename...`) to `TypeHUKPwd`
 * Add the shortcut to the Dock (right-click → `Add to Dock` )

#### 3. Permissions
Open `System Settings` → `Privacy & Security` → `Full Disk Access` and enable the following apps:
 * `Terminal.app`
 * `Shortcuts.app`
 * `TypeHUKPwd.applescript`. This will not be shown in the view, but has to be added by clicking the `+` button in the lower left corner, and selecting it from the __local__ `Applications` directory (i.e., `${HOME}/Applications/`, not `/Applications`).

Open `System Settings` → `Privacy & Security` → `System & App Protection Override` and enable the above apps here, as well. Note: on macOS prior to `27.3` use (`Device Cotrol and Data Access` instead of `System & App Protection Override`).
