# Android SDK + Jenkins + Ansible

## Install Android SDK

### Manually

```
# download the Android SDK via wget
# for the correct URL see http://developer.android.com/sdk/index.html
# and look in the section "SDK Tools Only"
wget <link from the above website>
# example
# wget http://dl.google.com/android/android-sdk_r24.2-linux.tgz
# unpack it
tar zxvf filename

# Add the new directory to your patch
# assumes you exported it to /opt/
# this must be set for the Jenkins user
export ANDROID_HOME="/opt/android-sdk-linux"
export PATH="$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools:$PATH"

// run this as Jenkins user
android update sdk --no-ui
```

### Through Jenkins plugin

Install the following plugin on Jenkins:

https://plugins.jenkins.io/android-emulator

### Through Ansible

https://galaxy.ansible.com/nickp666/android-sdk/

## Accept licenses

```
export ANDROID_HOME="/opt/android-sdk-linux"
export PATH="$ANDROID_HOME/tools/bin:$ANDROID_HOME/platform-tools/bin:$PATH"

# Android SDK Tools 25.2.3 and lower. Install the latest `platform-tools` for android-25
android update sdk --no-ui --all --filter platform-tools,android-25,extra-android-m2repository

# Android SDK Tools 25.2.3 and higher
sdkmanager --update
```

## Build android project

```
./gradlew assembleRelease
```

## References

http://www.vogella.com/tutorials/JenkinsAndroid/article.html\

https://stackoverflow.com/questions/39760172/you-have-not-accepted-the-license-agreements-of-the-following-sdk-components

http://www.vogella.com/tutorials/JenkinsAndroid/article.html

https://github.com/nickpack/ansible-role-android-sdk

https://galaxy.ansible.com/nickp666/android-sdk/