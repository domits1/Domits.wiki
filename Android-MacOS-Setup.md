# How to Set Up Android Studio for React Native Development on macOS

## Step 1: Install Homebrew
1. Make sure you have Homebrew downloaded on your Mac.
2. Run the following code (in your terminal) if you haven't downloaded Homebrew yet:
```cmd
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
## Step 2: Install Node.js and Watchman
1. Run the following commands in Terminal to install Node.js and Watchman:
```cmd
brew install node
brew install watchman
```
2. Verify Node.js version to ensure it’s 18.18 or newer
```cmd
node -v
```
3. Verify Watchman installation:
```cmd
watchman -v
```

## Step 3: Install Java Development Kit (JDK)
1. Install the OpenJDK 17 using Homebrew:
```cmd
brew install --cask zulu@17
```
2. Get to the path where cask was installed to find the JDK installer and copy the highlighted path (blue marked, but this is different for everyone so don't copy mine):
```cmd
brew info --cask zulu@17
```
<img width="573" alt="image" src="https://github.com/user-attachments/assets/ef5a3784-26c0-4ca0-b615-e614475c0c81">

3. Open finder go to the `Go` tab and click `go to folder`
<img width="214" alt="image" src="https://github.com/user-attachments/assets/dd6fbcd0-9ca5-4d21-9f6a-07d445c70a17">

4. Paste the copied path in the search:
<img width="463" alt="image" src="https://github.com/user-attachments/assets/e385ff3b-2479-4e1d-be55-790d7fadb66b">

5. Double click to install the package

6. Add or update your JAVA_HOME environment variable:
	• open terminal
	• Add the following line:
```cmd 
export JAVA_HOME=/Library/Java/JavaVirtualMachines/zulu-17.jdk/Contents/Home
```

7. Verify JDK installation:
```cmd
java -version
```


