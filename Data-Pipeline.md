_Sensor -> Particle Cloud -> Google Pub/Sub -> Firebase Function -> Firestore_

1. **Sensor**: Data is packaged into 255 byte payloads. This includes the water temp, internal temp, depth, time, acceleration in x & y, and if it is the begging and end of the dive it will include the GNSS coordinates in Lat Long.
2. **Particle Cloud**: Data from the sensors are received under the topic of data? and then passed on to the Google integration.
3. **Google Pub/Sub**: Each sensor will have its own pub/sub topic maybe?
4. **Firebase Function**: This code will trigger whenever there is new data from the Pub/Sub topic that it is subscribed too. The data is base64 encoded and consists of a simple string of numbers. There are no descriptors to indicate what each number means. This is to save on data usage.
5. **Firestore**: This is the final destination of the data. Its layout is described in the Wikis Schema page.
