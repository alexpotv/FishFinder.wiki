The data used for training and testing the model are frames captured directly from the [Monterey Bay Aquarium's Live Shark Cam](https://youtu.be/K279u4daI-k). Such a frame could look something like this:

![out3](https://user-images.githubusercontent.com/59039919/170269342-cb6adfbc-30e1-4896-90e6-21ff5b85a670.png)

# Data capture

Data is captured using the custom-built frame-fetcher tool. This tool works in the following way:

* Generates a direct URL from the YouTube live-stream
* Connects to the live-stream for a set period of time
* Saves a frame every few seconds

Each time the frame-fetcher tool is ran, a **new directory** is created and timestamped in `raw_data`, containing the selected frames.