This project is to research test automation options for xBox One and PS4

# Goal
Run functional black-box test from a CI server on the xBox One and PS4

# Use case:
1. Search for an app, i.e. Netflix, Amazon Video or MLB.TV
2. Select specific app, i.e. MLB.TV
3. Install the app
4. Register a user via the app
5. Search for a video stream, i.e. movie “The Matrix”
6. Start the stream
7. Assert that stream has started

# Challenges
1. How to access objects on a device by objectID or name and not by X,Y coordinates?
2. How to identify & select objects by objectID/name in the app?
3. How to trigger object events?
4. How to assert object's state?
5. How to assert video stream?
6. Can xBox be virtualized? To run xBox tests on emulated device, instead of physical xBox device.
 1. Can tests written to run on xBox One hardware run on [Windows 10 xBox](http://support.xbox.com/en-US/browse/xbox-on-windows), [xBox App for PC](https://www.microsoft.com/en-us/store/p/xbox/9wzdncrfjbd8)?
7. Can PS4 be virtualized?

# What's out there
Netflix seem to have in-house solutions for ([Automated Testing on Devices](http://techblog.netflix.com/2016/08/automated-testing-on-devices.html)).

# Approaches 

##for xBox One:
1. Emulate controller
	https://github.com/360Controller/360Controller/
2. Use controller APIs directly
3. Intercept console's server calls for assertion and command injections via router, i.e. https://www.dd-wrt.com/site/
4. Use (and expand) Selenium or Appium for xBox One automation. [xBox One is UWP platform](https://msdn.microsoft.com/en-us/windows/uwp/xbox-apps/index). Therefore these seem to be the most feasible automation solution:
 1. [Setup UWP Dev environment for xBox One](https://msdn.microsoft.com/en-us/windows/uwp/xbox-apps/development-environment-setup)
 2. Use [Windows Application Driver (WinAppDriver) with Appium] (https://blogs.windows.com/buildingapps/2016/11/16/windows-application-driver-for-pc-integrates-with-appium/#dGXrBA11l65WsGcG.97). 
 3. [See samples of WinAppDriver on Github](https://github.com/Microsoft/WinAppDriver/tree/master/Samples).
 4. Good walkthrough of [Automated UI testing of a UWP app using Appium](https://medium.com/@yostane/automated-ui-testing-of-a-uwp-app-using-appium-dc10d8df6631#.1nrcysehx)

5. Ideas for Video stream test automation:
 1. [Automated and Manual Video Quality Testing](https://www.gl.com/automated-video-quality-testing.html)
 2. [How JW Player does video player testing with QA automation tools](https://www.jwplayer.com/blog/how-jw-player-does-video-player-testing-with-qa-automation-tools/)


##for PS4:
2. Use controller APIs in similar way as android/iOS apps do for controlling console
	CompanionUtil library for Android/IOS to interact with the gaming console