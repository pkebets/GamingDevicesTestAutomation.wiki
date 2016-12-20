This project is to research test automation options for xBox One.

# Goal
Run functional black-box test from a CI server on the xBox One.

# Use case:
1. Search for an app, i.e. Netflix, Amazon Video or MLB.TV
2. Select specific app, i.e. MLB.TV
3. Install the app
4. Register a user via the app
5. Search for a video stream, i.e. movie “The Matrix”
6. Start the stream
7. Assert that stream has started

# Challenges
1. How to access objects by objectID or name and not by X,Y coordinates?
2. How to identify & select objects by objectID/name in the xBox apps?
3. How to trigger object events?
4. How to assert object's state?
5. How to assert video stream?

# What's out there
Netflix seem to have in-house solutions for ([Automated Testing on Devices](http://techblog.netflix.com/2016/08/automated-testing-on-devices.html)).



# Approaches 