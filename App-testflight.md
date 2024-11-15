Part of this documentation is only for MacOS.

To be done on Mac:

To get the app on TestFlight you need to have Xcode, make sure the build runs first by running Command + R or going to product > run. Once you confirm that the build runs you go to Product > Archive, after the build completes you can select where to distribute the app, select TestFlight and then press distribute app. 

Can be done on other OS: 

Once you've gotten a build on TestFlight you first need to validate it on appstoreconnect. Once you get access to appstoreconnect you go to Apps > Domits. Here you can see the build you just distributed, sign the compliance and the build should be updated on TestFlight in a few minutes.


For App Store live submission: 

Follow the same process in Xcode however select appstoreconnect instead of TestFlight when you have to choose where to distribute.
We submitted a request and it got rejected. Make sure that there is no empty features on the app, so remove any unnecessary frontend that has no functionality. Also provide a working test account for the reviewers to be able to log into.


#Xcode errors

## Xcode delegate file not found error


### the problem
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

### the problem
You can possible get this error after xml or npm changes,the cause is not clear

### How do you solve the problem?

First `cd ios` and run: `rm -rf Podfile.lock` and `rm -rf Pods`. after you have removed both files run: `pod install` also inside the ios folder

