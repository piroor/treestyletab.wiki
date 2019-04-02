You can run Firefox with new another profile, without losing your daily profile. Firefox accepts following two command line options to do it:

- `-profile`: allows you to specify the location of the profile to be used. Even if there is no such folder, Firefox automatically creates it.
- `-no-remote`: allows you to start the Firefox separately from the running Firefox with your default profile.

# On Windows

1. Create a shortcut to the file `firefox.exe`. Generally it exists at the location `C:\Program Files\Mozilla Firefox\firefox.exe`.
2. Open the property dialog of the shortcut you created at the step 1.
3. At the linked location field, add parameters `-no-remote -profile "(path to a blank folder)"`. For example, it will be `"C:\Program Files\Mozilla Firefox\firefox.exe" -no-remote -profile "%temp%\fxprofile"`

# On Linux

1. Open a terminal window.
2. Create a blank directory, like: `mkdir -p /tmp/fxprofile`
3. Run Firefox with options `-no-remote -profile "(path to a blank folder)"`. For example, the command line will be `firefox -no-remote -profile /tmp/fxprofile`.

# On macOS

1. Open a terminal window.
2. Create a blank directory, like: `mkdir -p /tmp/fxprofile`
3. Run Firefox with options `-no-remote -profile "(path to a blank folder)"`. For example, the command line will be `/Applications/Firefox.app/Contents/MacOS/firefox -no-remote -profile /tmp/fxprofile`.