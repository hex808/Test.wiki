# Schema
You can manually modify config/config.yml.
## Path Settings
### apk_signer
Set up your apk signer and keystore paths
```yaml
apk_signer:
  /home/foo/Android/Sdk/build-tools/30.0.3/apksigner sign --ks /home/chunyangchen/.android/debug.keystore --ks-pass pass:android --key-pass 
```
### zip_align
Set up your zip align tool
```yaml
zip_align: /home/foo/Android/Sdk/build-tools/30.0.3/zipalign
```
### java_home_path
Set up your jdk path
```yaml
java_home_path:
  /home/foo/android-studio/jre/ 
```
### sdk_platform_path
Set up your Android SDK path
```yaml
sdk_platform_path:
  /home/foo/Android/Sdk
```

## Auto-login settings
Set up auto-login configs.
1. For Facebook:
```yaml
auto-login:
  activity: .ui.authentication.mediaauth.AuthActivity
  method: facebook
  packageName: com.Alltrails.alltrails
```
2. For username and password:
```yaml
auto-login:
  method: pass
  username:'1234'
  password:'912345'
  activity: .ui.authentication.mediaauth.AuthActivity
  packageName: com.Alltrails.alltrails
```
## Facebook account setting
```yaml
default_facebook: # default Facebook account
  password: '1234'
  username: '912345'
```
## Emulator Settings
### Default emulators
```yaml
emulators:
  default:
  - phone-vertical
  - phone-horizontal
```
### Emulator aliases
```yaml
emulators:
  alias:
    phone: emulator-5554
    phone-horizontal: emulator-5558
    phone-vertical: emulator-5554
```
## Other settings
```yaml
font_size: "normal"
dark_mode: "false"
arm64: "true" # true if your devices are using arm64 architecture, otherwise false
```
# Example
```yaml
apk_signer:
  /home/foo/Android/Sdk/build-tools/30.0.3/apksigner sign --ks /home/foo/.android/debug.keystore --ks-pass pass:android --key-pass pass:android
zip_align: /home/foo/Android/Sdk/build-tools/30.0.3/zipalign
auto-login:
  activity: .ui.authentication.mediaauth.AuthActivity
  method: facebook
  packageName: com.Alltrails.alltrails
default_facebook: # default Facebook account
  password: '1234'
  username: '912345'
emulators:
  alias:
    phone: emulator-5554
    phone-horizontal: emulator-5558
    phone-vertical: emulator-5554
  default:
  - phone-vertical
  - phone-horizontal
  #alias of emulators
  phone-vertical:
    name:
      emulator-5554
  phone-horizontal:
    name:
      emulator-5558
  tablet-vertical:
    name:
      emulator-5560
  tablet-horizontal:
    name:
      emulator-5556
java_home_path:
  /home/foo/android-studio/jre/ 
sdk_platform_path:
  /home/foo/Android/Sdk
font_size: "normal"
dark_mode: "false"
arm64: "false"
```