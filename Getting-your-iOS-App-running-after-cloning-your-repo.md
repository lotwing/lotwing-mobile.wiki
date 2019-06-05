### First step

After cloning the repo enter into the `../ios` subfolder in your terminal and run the `pod install` command. 


### There are three ways to run the iOS app as a developer: 

(1) Running two terminal commands: `expo start` in one window and then, in another window, run `react-native run-ios`

(2) Run `expo start` in the terminal from within the top `lotwing-mobile` folder and then click the play/run button in the XCode xcworkspace (not the xcodeproj) once `expo start` has finished running.

The third way, is a path that I stopped working because Mapbox doesn't play perfectly with Expo. I'd try one of the two methods above after or before running pod install to see if you get a clean build. With that warning, the third and final way that you can theoretically run the app is by:

(3) Running `expo start` and then scanning the QR code with the expo app


### How your xcworkspace should look after `pod install`:
![How the Lotwing XCode xcworkspace appears](https://drive.google.com/file/d/0B_jNou2Zu98fU2h4XzhzRUhEM21iaFBEYUpWWkNzaVNhT05B/view?usp=sharing)
