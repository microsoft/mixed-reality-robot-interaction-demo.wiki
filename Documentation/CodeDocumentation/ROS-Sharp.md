# 2.3 Ros\#

[Ros#](https://www.github.com/EricVoll/ros-sharp.git) is our preferred way to connect Unity's Mixed Reality with the ROS-World. Ros# is a .NET based client that connects to a Ros-Bridge-Server using Websockets. Ros-sharp is primarily written for Unity applications and actively maintained forks for UWP based applications are available.

The [official documentation](https://www.github.com/siemens/ros-sharp.git) of the main-repository contains a detailled Wiki on how to get started with Ros#.

Ros# basically consists of two components. First, there is the Ros-Sharp library and then there are Unity Scripts using this library. Since it probably is more important to explain how the Unity scripts work (since these would be touch points) we will put most work into that.

## Ros\# Library

The Ros# library implements four things:

| Component name | Description |
|----------------|-------------|
| Networking     | It implements different types of Websocket implementations to support a variety of frameworks. It either implements the WebSocket on its own or wraps existing Websocket implementations. |
| Subscribing/Publishing/Advertising | The RosSocket mainly handles Subscribing, Publishing and Advertising of topcis. It maintains a Dictionary of Subscribers, Publishers and Advertisers and forwards messages accordingly |
| Message Deserialization | There are different types of serializers available. For that there is a `ISerializer` interface available, which can be used to implement other types of Serializers easily. |
| Message Types/Classes | Ros# comes with over 200 message types. Furthermore user's can easily create custom messages by inheriting certain base classes. |

The vanilla Ros\# library sadly does not support UWP applications, which is why the fork we use was created. The reason for that is AOT compilability and Unity's powerful IL2CPP compiler.

## Ros\# Unity scripts

The main script in Ros\# is `RosConnector.cs`. There should always only be one instance of this script active.
The RosConnector maintains a reference to a `RosSocket` which is used for the actual communication. For this demo the RosConnector was extended with automatic Re-Connection features, which try to re-connect to the RosBridgeServer as soon as the connection has been lost.

Other important scripts are the **`UnitySubscriber<T>`** and **`UnityPublisher<T>`** scripts. These scripts wrap the library's Subscriber and Publisher on MonoBehaviour scripts. It is important to know, that the WebSocket lives in a Thread. This results in Messages being received in non-Main-Threads. This is why the standard `UnitySubscriber` implementation waits for the next `Update()` call to process the message. The `Update` method is invoke on the main thread and can therefore safely be used to update GameObjects and UI.

In our demo the `UnitySubscriber` and `UnityPublisher` are extended to auto-re-publish/subscribe as soon as the connection to the RosBridgeServer is re-established.

The default implementation of the `UnitySubscriber` and `UnityPublisher` require to live on the same GameObject as the RosConnector is. This has the advantage of all Ros-Related Scripts to be in one place, but might be limiting if one is heavily working with prefabs and dynamic robot loading etc. In that case these two scripts can easily be modified to accept References to the current RosConnector.

## How to create custom Subscribers

If you want to create custom subscribers for custom Ros-Messages do the following:
Create a script  

```C#
using RosSharp.RosBridgeClient;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class MyCustomSubscriber : UnitySubscriber<MyCustomMessageType> {

    private MyCustomMessage lastReceivedMessage;
    private bool messageReceived = false;

    protected override void Start(){
        base.Start();
    }

    protected override void ReceiveMessage(MyCustomMessageType msg){
        lastReceivedMessage = msg;
        messageReceived = true;
    }

    void Update(){
        if(messageReceived){
            //process your message on the main thread here

            messageReceived = false;
        }
    }
}

public class MyCustomMessageType : Message {
    //The message name (!Not the topic)
    public override string RosMessageName => "rosgraph_msgs/Clock";

    //The fields your custom message type should have
    public string MyField { get; set; }
}
```

Note that this implementation only remembers the last message that was received. You can of course also implement a `List<MyCustomMessageType>` where you keep all received messages and process them in the next Update frame.

### Things to watch out for when working with Ros\#

- The WebSocket implementations for UWP and non-UWP behave differently: The Non-UWP implementation triggers the event `OnConnectionLost` when the connection is actually lost and when it was cleanly closed. The UWP websocket only triggers the `OnConnectionLost` event when the connection was cleanly closed, which requires a live-signal-like implementation of the connection tracker. The current implementation subscribes to the `/clock` topic and assumes that a connection is lost whenever the clock was not received for more than 2 seconds, which then triggers re-connection loops.
