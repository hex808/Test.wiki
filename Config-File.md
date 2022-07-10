# Schema
You can manually modify config/config.yml.
```yaml
apk_signer:
  /home/foo/Android/Sdk/build-tools/30.0.3/apksigner sign --ks /home/chunyangchen/.android/debug.keystore --ks-pass pass:android --key-pass pass:android
zip_align: /home/foo/Android/Sdk/build-tools/30.0.3/zipalign
auto-login:
  activity: .ui.authentication.mediaauth.AuthActivity
  method: facebook
  packageName: com.Alltrails.alltrails
default_facebook:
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
  /home/foo/Android/Sdk  # For Macbook
font_size: "normal"
dark_mode: "false"
```