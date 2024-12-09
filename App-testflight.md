Part of this documentation is only for MacOS.

To be done on Mac:

To get the app on TestFlight you need to have Xcode, make sure the build runs first by running Command + R or going to product > run. Once you confirm that the build runs you go to Product > Archive, after the build completes you can select where to distribute the app, select TestFlight and then press distribute app. 

Can be done on other OS: 

Once you've gotten a build on TestFlight you first need to validate it on appstoreconnect. Once you get access to appstoreconnect you go to Apps > Domits. Here you can see the build you just distributed, sign the compliance and the build should be updated on TestFlight in a few minutes.


For App Store live submission: 

Follow the same process in Xcode however select appstoreconnect instead of TestFlight when you have to choose where to distribute.
We submitted a request and it got rejected. Make sure that there is no empty features on the app, so remove any unnecessary frontend that has no functionality. Also provide a working test account for the reviewers to be able to log into.


# Xcode errors

## Xcode delegate file not found error


### The problem
There could be a problem that occurs out of nowhere in Xcode that says: delegate file not found. and as long as this error occurs your not able to build de simulator or publish the app file into testflight.

### How do you solve the problem?

- Reïnstall Xcode and the pods
- Eventually deinstalled gem and ruby and redownloaded all of it and also give full disc premission in the terminal
- After the full disc premission the pod install might perform the actuall installation.
- After everything was done you might get a flipper error: but the flipper error was easily solved by running `export NO_FLIPPER=1` - 
`cd ios` - `pod install`
- After following these steps, go to Xcode, click on Product and then Clean Build Folder.
- Then click on Product again and select Build, and that should solve the issue.


## Xcode CacheLocality Static assertion failed due to requirement error
![Screenshot 2024-11-04 at 15 08 44](https://github.com/user-attachments/assets/283251c1-7266-405c-b13a-45212769a9c6)

### The problem
You can possible get this error after xml or npm changes,the cause is not clear

### How do you solve the problem?

First execute `export NO_FLIPPER=1` in the domits/app/domits folder the `cd ios` and run: `rm -rf Podfile.lock` and `rm -rf Pods`. after you have removed both files run: `pod install` also inside the ios folder


## AnimatedSensorModule error
<img width="801" alt="image" src="https://github.com/user-attachments/assets/b8401a8c-b997-4278-b2e0-eb79b83067f1">

### The problem
After changing some aws-amplify packages in package.json, this error could pop up when trying to start up Xcdoe.

### How do you solve the problem?
First of all revert all the changes back though your code editor. After you have reverted the changed back (package.json) you go to the `ios` folder and run `pod install --repo-update` in the terminal. 

After you run the line in the terminal most there might be chance that this error pops up (after you try to start Xcode again):
<img width="811" alt="image" src="https://github.com/user-attachments/assets/feecd718-fb13-43d6-901c-386da4f425a6">
but this error basicaly means that you have to clear the build and rebuild in xcode.

as a last step it might complain about flipper again but for this issue you just run (cd .. out of ios folder) `export NO_FLIPPER=1` then you `cd ios` and finally run `pod install`
 

## React-RCTFabric Problem
<img width="705" alt="Screenshot 2024-12-03 at 14 42 39" src="https://github.com/user-attachments/assets/7c0c07b7-e0d0-412e-8c56-5e675fed4a19">

### How do you solve the problem?
First go into the Domits/app/Domits folder and delete the `node_modules` folder. After you have deleted the node_modules run `npm install`, right after run `cd iOS` and run `pod install`. After all the runs go to Xcode and press `product` and clear the build, after the build is cleared you build it again. 

There might be a chance you get the cache loyalty problem but then you can check that also in here (above this problem there should be a cache loyalty problem (See problem above)

as a last step it might complain about flipper again but for this issue you just run (cd .. out of ios folder) `export NO_FLIPPER=1` then you `cd ios` and finally run `pod install`
 