## How to Set Up Android Studio and Configure for React Native Development


### Step 1: Install choco
1. Open **Command Prompt** as an administrator.
2. Run the following command:

   ```cmd
   choco install -y nodejs-lts microsoft-openjdk17
   ```

### Step 2: Download and Install Android Studio
1. Download Android Studio from the official website: [Download Android Studio Emulator](https://developer.android.com/studio)
2. Install Android Studio by following the setup wizard.



### Step 3: Configure SDK Components
1. Open Android Studio.  
   ![image](https://github.com/user-attachments/assets/dda54411-0e0c-4f9b-a101-15f527781a76)
2. Click on **More Actions**, then select **SDK Manager**.
3. In the **SDK Platforms** tab:
   - Enable **Show Package Details**.
   - Select the following components:
     - **Android 15.0 ("VanillaIceCream")**  
       - Google Play Intel x86_64 Atom System Image
     - **Android 14.0 ("UpsideDownCake")**  
       - Android SDK Platform 34  
       - Sources for Android 34  
       - Intel x86_64 Atom System Image  
       - Google Play Intel x86_64 Atom System Image

4. Switch to the **SDK Tools** tab:
   - Check **Show Package Details**.
   - Expand **Android SDK Build-Tools**.
   - Select **version 35.0.0**.



### Step 4: Set the ANDROID_HOME Environment Variable
1. Open **Windows Control Panel**.
2. Navigate to:  
   **User Accounts > User Accounts > Change my environment variables**.
3. Create a new **ANDROID_HOME** user variable:
   - Name: `ANDROID_HOME`
   - Value: `%LOCALAPPDATA%\Android\Sdk`
4. Click **OK** to save.

![image](https://github.com/user-attachments/assets/d2cc4464-91b4-449e-9bf0-5c826fe8edec)


### Step 5: Add `platform-tools` to PATH
1. Open **Windows Control Panel**.
2. Navigate to:  
   **User Accounts > User Accounts > Change my environment variables**.
3. Select the **Path** variable and click **Edit**.
4. Click **New** and add the following path:

   ```
   %LOCALAPPDATA%\Android\Sdk\platform-tools
   ```



### Step 6: Verify Environment Variables
1. Open a new **Command Prompt** window.
2. Open **PowerShell** and run:

   ```powershell
   Get-ChildItem -Path Env:\
   ```
3. Verify that `ANDROID_HOME` is listed.



Here’s a refined version of **Step 6** with added clarity and structure:

---

### Step 6: Open Android Emulator and Run Your App

#### 1. Navigate to the Android Directory
- Locate and open the folder where your Android project resides:

  ```
  Domits\App\Domits\Android
  ```

#### 2. Add a New Virtual Device
- Open **Android Studio**.
- Navigate to the **AVD Manager** (Android Virtual Device Manager).
- Create a new virtual device:
  - Select a device, such as **Pixel 8 Pro**.
  - Configure it with your preferred settings.
  - Finish setup and start the emulator.

#### 3. Start the Metro Bundler
- Open your terminal.
- Run the following command to start the Metro Bundler:

  ```bash
  npx react-native start
  ```

#### 4. Connect a Physical Android Device (Optional)
- If you want to use a physical Android device instead of the emulator:
  1. **Enable Android Debugging** on your phone:
     - Go to **Settings > Developer Options**.
     - Toggle on **USB Debugging** (for wired) or **Wireless Debugging** (for wireless).
  2. **Connect the Device**:
     - **Wired:** Use a USB cable to connect the device to your computer.
     - **Wireless:** Follow the steps to pair your device via wireless debugging in Android Studio or your terminal.

#### 5. Run Your React Native App
- Once your emulator or physical device is ready, run the app with:

  ```bash
  npx react-native run-android
  ```



### [React Native Setup](https://reactnative.dev/docs/environment-setup)
This is the official React Native environment setup guide:  
[React Native Setup](https://reactnative.dev/docs/environment-setup)



