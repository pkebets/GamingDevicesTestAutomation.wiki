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

# What's out there
Netflix seem to have in-house solutions for ([Automated Testing on Devices](http://techblog.netflix.com/2016/08/automated-testing-on-devices.html)).

# Approaches 
1. Emulate controller
	https://github.com/360Controller/360Controller/
2. Use controller APIs in similar way as android/iOS apps do for controlling console
	CompanionUtil library for Android/IOS to interact with the gaming console
3. Intercept console's server calls for assertion and command injections via router, i.e. https://www.dd-wrt.com/site/
4. can we use (or extend) Selenium for xBox One automation? Since xBox is ([UWP](https://msdn.microsoft.com/windows/uwp/get-started/whats-a-uwp#related-topics)) platform.