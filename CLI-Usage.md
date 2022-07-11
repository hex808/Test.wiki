# Basic CLI Usage
```console
foo@bar AccessibilityTool % python accessibility_tool.py --help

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

```console
foo@bar AccessibilityTool % python accessibility_tool.py config --help

Usage: accessibility_tool.py config [options] command [args]...

  Manage config.

Options:
  --help  Show this message and exit.

Commands:
  auto_login  Set up User credentials and apk information for auto login.
  emulator    Set up Android emulators for testing App Accessibility.

```
#### Auto_login Command
```console
foo@bar AccessibilityTool % python accessibility_tool.py config auto_login --help

Usage: accessibility_tool.py config auto_login [options]

  Set up User credentials and apk information for auto login.

Options:
  --pass, --p TEXT      Format:[username:password:activity:package_name], set
                        up [username] , [password], [activity] and
                        [package_name] for the apk in the config file.
  --facebook, --f TEXT  Format:[activity:package_name], set up [activity] and
                        [package_name] for the apk in the config file.
  --setting TEXT        Format:[username:password], set up default [username]
                        and [password] for logging in to the facebook.
  --delete, --d         Deletes auto-login configs.
  --help                Show this message and exit.

```
##### Use username and password

```Bash
# Use username and password to log in to the app and define the activity name and the package name of the login page.
python accessibility_tool.py config auto_login --pass username:passwd:.ui.authentication.mediaauth.AuthActivity:com.Alltrails.alltrails
```
##### Use Facebook

```Bash
# Use a Facebook account to log in to the app and define the activity name and the package name of the login page
python accessibility_tool.py config auto_login --facebook .ui.authentication.mediaauth.AuthActivity:com.Alltrails.alltrails
```
##### Default Facebook setting

```Bash
# Set up a default facebook account that will be used to log in to the system
python accessibility_tool.py config auto_login --setting username:passwd
```
##### Delete auto-login configs

```Bash
# Delete auto-login configs
python accessibility_tool.py config auto_login --delete
```

#### Emulator Command
```console
foo@bar AccessibilityTool % python accessibility_tool.py config emulator --help

Usage: accessibility_tool.py config emulator [OPTIONS]

  Set up Android emulators for testing App Accessibility.

Options:
  --add, --a TEXT     Format:[alias:name], adds an [alias] for the emulator
                      [name].
  --delete, --d TEXT  Format:[alias], delete an [alias].
  --help              Show this message and exit.
```
##### Add alias for emulators
```Bash
# Add alias "test" for the emulator "emulator-5554"
python accessibility_tool.py config emulator --add test:emulator-5554

# Add aliases for multiple emulators
python accessibility_tool.py config emulator --add test:emulator-5554 --add test2:emulator-5556
```

##### Delete emulator configs
```Bash
# Add alias "test" for the emulator "emulator-5554"
python accessibility_tool.py config emulator --delete
```
### Detect Command
```
foo@bar AccessibilityTool % python accessibility_tool.py detect --help

Usage: accessibility_tool.py detect [options]

  Detect Accessibility issues.

Options:
  --input, --i DIRECTORY   The path of files that are being detected
                           [default: ./input]
  --device, --d TEXT       Uses device to test accessibility issues  [default:
                           phone-vertical, phone-horizontal]
  --scan                   Uses Xbot to scan to generate screenshots.
  --ui, --u                Uses UI Checker to generate accessibility report of
                           UI in json format
  --screenshot_issue, --s  Uses OwlEye to generate screenshots of errors
  --all, --a               Uses all the tools(Xbot, UI checker, deer and
                           OwlEye)
  --help                   Show this message and exit.
```
#### Define path of input files
```bash
# Default path will be ./input
python accessibility_tool.py --input ./input
```
#### Define Android devices
```bash
# Use device to test accessibility issues
python accessibility_tool.py --d phone-vertical
# Use multiple devices
python accessibility_tool.py --d phone-vertical --d phone-horizontal
```
#### Generate screenshots
```bash
python accessibility_tool.py --scan
```
#### Generate accessibility report in json format
```bash
python accessibility_tool.py --ui
```
#### Generate screenshots of errors
```bash
python accessibility_tool.py --screenshot_issue
```
#### Uses all the tools to detect accessibility issues.
```bash
python accessibility_tool.py --all
```