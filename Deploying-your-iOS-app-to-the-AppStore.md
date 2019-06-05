Once you are ready to release a new build to the AppStore get or keep `expo start` running and then follow the following steps.

### Make sure you have a couple items together
_A few things are important to make sure you have in place before starting this process:_

1. You should be a member of the Lotwing Team on the AppStore.
2. You are going to need a copy of the Lotwing Provisioning Profile.
3. You will need a personal Signing Certificate.
4. You should install TestFlight on your iPhone so you can receive updates

### Follow the following steps
1. Open xcworkspace
2. Look at your device type and make sure that the Generic iOS device type is selected
3. Update the build and/or version number of your app - _NOTE: This step is important!! You won't be able to push the archive to the AppStore without doing this because the AppStore doesn't accept builds with the same version and build number as a currently deployed archive_
4. Hit Product > Archive in the global Xcode file menu. ⏳This process takes awhile, maybe 15 minutes+
5. After the archive has completed a new window should open select to upload to the AppStore and fill in the following prompts, selecting the team Provisioning Profile and allow the archive to upload.  ⏳This process takes awhile, maybe 15 minutes+
6. Once things are uploading go to https://appstoreconnect.apple.com
7. In AppStore Connect navigate to MyApp > Lotwing > TestFlight
8. See Builds and select the build you just uploaded. Click on it to provide the proper export compliance. Once this is done members of the development team will automatically receive a push notification once the app is fully processed through the store.



