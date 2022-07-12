# Welcome to the Accessibility Tool wiki!

## Overview
Accessibility Tool's primary objective is to automatically detect accessibility issues of given apk files and auto-replay the bug. 

Following features have been provided by our tool:

- Generating screenshoots of apps where errors happened.
- Generating accessibility reports(in json format).
- Conducting tests can be conducted on different Android devices.
- Multithreading has been supported to speed up issue detection.

## Get Started

### System requirements

Currently **Accessibility Tool** only supports Linux and MAC OSX.
  
### Environment Setup

`cd AccessibilityTool`

`conda create --name <env> --file requirement.txt`

If the packages installation failed, try to use `pip install <package_name>`

### Usage

If this is your first time with Accessibility Tool you might want to read the following pages:

- [CLI-Usage](https://github.com/hex808/Test/wiki/CLI-Usage)
- [Config File](https://github.com/hex808/Test/wiki/Config-File)