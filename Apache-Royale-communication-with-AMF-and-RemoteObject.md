AMF is a great way to send data between an Apache Royale client and a backend server. The server could be written in Java, PHP, .NET, Ruby, Python and many other backend technologies.

Read more about AMF here :https://en.wikipedia.org/wiki/Action_Message_Format

Apache Royale supports AMF protocol and you to demonstrate it we provide two projects:

* RemoteObjectAMFTest: Is the Apache Royale Client that uses RemoteObject to communicate with the backend server to send and receive data via AMF.

* SampleAmfWebApp: Is a Java WebApp that uses Apache Flex BlazeDS to expose some data and objects through an AMF endpoint.

To run this example localy you can follow this steps. Note: At this time some parts of the example only can be build with maven, we'll be providing at same time ANT build, but this is not priority. If you're interested in ANT build you can submit a PR)

1. Build RemoteObjectAMFTest with maven using "mvn clean install". This generates the Apache Royale client.

2. Build SampleAmfWebApp with maven using "mvn clean install". This generates the Java Web App with AMF support and will overlay the RemoteObjectAMFTest client compiled in the previous step

3. Launch SampleAmfWebApp in the embedded Jetty web server with "java -jar target/SampleAmfWebApp-0.9.3-SNAPSHOT-exec.war". you should be in root SampleAmfWebApp folder. Notice: that SNAPSHOT number is just an example and can be different

4.- In a browser launch "http://localhost:8080" and you would see the following:

![Apache Royale communication with AMF and RemoteObject Example](https://pbs.twimg.com/media/Dbj86b4W4AACSfk.jpg:large)

## CompressedRemoteObject

A new RemoteObject, called CompressedRemoteObject, that performs compression has been added to Apache Royale. RemoteObjectAMFTest client and SampleAmfWebApp application has been updated to show this new feature. This remote object compress the AMF data with the zlib algorithm to improve the transfer times even more.

![CompressedRemoteObject Example]
(https://snag.gy/JZnRF8.jpg)


Enjoy!