# Basic CLI Usage
```
Usage: accessibility_tool.py [options] command [args]...

  Android Accessibility Tool

Options:
  --install-completion  Install completion for the current shell.
  --show-completion     Show completion for the current shell, to copy it or
                        customize the installation.
  --help                Show this message and exit.

Commands:
  config  Manage configs.
  detect  Detect Accessibility issues.
  replay  Replay bugs.
```
## Examples:
### Command Help
To see a list of available commands run `python accessibility_tool.py --help`.

For help with an individual command run `python accessibility_tool.py <command> --help`. 

### Config Command

```
Usage: accessibility_tool.py config [options] command [args]...

  Manage config.

Options:
  --help  Show this message and exit.

Commands:
  auto_login  Set up User credentials and apk information for auto login.
  emulator    Set up Android emulators for testing App Accessibility.

```
#### Auto_login Command
```
Usage: accessibility_tool.py config auto_login [options]

  Set up User credentials and apk information for auto login.

Options:
  --pass, --p TEXT      Format:[username:password:activity:package_name], set
                        up [username] , [password], [activity] and
                        [package_name] for the apk in the config file.
  --facebook, --f TEXT  Format:[activity:package_name], set up [activity] and
                        [package_name] for the apk in the config file.
  --setting TEXT        Format:[username:password], set up default [username]
                        and [password] for loging into the facebook in the config file.
  --delete, --d         Deletes auto-login configs.
  --help                Show this message and exit.

```
##### Log in using username and password
Use username and password to log in to the app and define the activity name and the package name of the login page.

```Bash
python accessibility_tool.py config auto_login --pass username:passwd:.ui.authentication.mediaauth.AuthActivity:com.Alltrails.alltrails
```
##### Log in using Facebook
**Use a Facebook account to log in to the app and define the activity name and the package name of the login page**

```Bash
python accessibility_tool.py config auto_login --facebook .ui.authentication.mediaauth.AuthActivity:com.Alltrails.alltrails
```
##### Default Facebook setting
**Set up a default facebook account that will be used to log in to the system**

```Bash
python accessibility_tool.py config auto_login --setting username:passwd
```
##### Delete auto-login configs
**Delete auto-login configs**
```Bash
python accessibility_tool.py config auto_login --delete
```


#### Emulator Command
```
Usage: accessibility_tool.py config emulator [OPTIONS]

  Set up Android emulators for testing App Accessibility.

Options:
  --add, --a TEXT     Format:[alias:name], adds an [alias] for the emulator
                      [name].
  --delete, --d TEXT  Format:[alias], delete an [alias].
  --help              Show this message and exit.
```