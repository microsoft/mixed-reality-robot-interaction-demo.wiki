# 2.4 Unity App Architecture

## 2.4.1 Assembly definitions

The Unity Apps mainly live within the `/Assets` folder. If not configured differently, Unity compiles all Scripts into one assembly called "Assembly-CSharp". This behaviour is not preferred in bigger projects, since every update in a single script causes its complete assembly to be recompiled. Furthermore, all scripts being in one assembly might result in an unclean architecture since references to other namespaces can be used uncontrolled.

This can be solved by using `Assembly Definition Files (*.asmdef)`, which this project does. It does not only make it easier to have a cleaner architecture, it also speeds up builds and Editor-Time-Updates. Namespaces in a certain assembly can of course only access namespaces, if the assembly of the desired namespace is linked to its own namespace as a dependecy. Keep that in mind, if you want to edit the project for your own purposes.

## 2.4.2 Modularity

Sadly, Unity makes it easy to wildly reference namespaces (including circular references) within one assembly. Assigning references through the Editor further increases possible confusion.

To limit these effects this project uses a Service-Offerer and Service-Consumer structure. There is one `singleton` called `Toolkit`, which allows service offerers and consumers to register. Interface definitions make it easy to add new service offerers and consumers flexibly.

The `Toolkit` class inherits from `MonoBehaviour` and thus its `Update` method is called once a frame. In this Update method all registered `ServiceOfferers` are checked to see if they have new messages, and if so, the messages are collected and sent to be consumed by the `ServiceConsumers`.

Since the `Toolkit` class is a singleton, it can be accessed by any other class without a direct reference to it. This way all other classes can easly register service offerers and consumers.

### 2.4.3 Adding ServiceOfferers

To add new `ServiceOfferers` do the following:
Add a new class, which implememnts the interface `IServiceOfferer` such as in this example.

```C#
//You class can, but does not have to inherit MonoBehaviour
public class MyCustomServiceOfferer : IServiceOfferer<IServiceMessage>
{
    public void ReportMessageBroadcasted();
    public int Priority { get; }
    public string GetServiceName();
    public T RetrieveServiceItem();
    public bool HasMessage();
    public bool SendMessageToNewSubscribers { get; }
}
```

|Member Name|Type|Description
|-----------|----|-----------
| HasMessage | bool | If true, the Toolkit will query this ServiceOfferer for a new message, which will be broadcasted to all of its consumers. |
| RetrieveServiceItem | T : IServiceMessage | A method returning the current message. The type has to implement the `IServiceMessage` interface |
| ReportMessageBroadcasted | void | Is called after a message was collected and forwarded to all receivers. Is not called if no message was collected in a certain cycle. |
| Priority | int | The `ServiceOfferers` are queried according to their Priority. (Lower means higher priority). This enables users to have a deterministic sequence of events. |
| GetServiceName | string | Returns the name of this service. Has to be uniqe. Is used to match offerers and consumers during registration. |
| SendMessageToNewSubscribers | bool | Indicates wheather or not in the case of a ServiceOfferer existing already, and a new ServiceConsumer registering, the newly registering ServiceConsumer should be updated with the last message broadcasted by this ServiceOfferers. That is helpful for example if the ServiceOfferer broadcasts the state of something.  |

Then somewhere the ServiceOfferer has to be registered with the Toolkit singleton.

```C#
//Create and keep a reference in order to create messages later on.
MyCustomServiceOfferer myOfferer = new MyCustomServiceOfferer();
Toolkit.singleton.RegisterServiceOfferer(myOfferer);
```

If your ServiceOfferer inherits from MonoBehaviour and is attached to a GameObject as a Component you can also do:

```C#
public void Start(){
    Toolkit.singleton.RegisterServiceOfferer(this)
}
```

### 2.4.4 Adding ServiceConsumers

`ServiceConsumers` have to implement the (simple) `IServiceConsumer<IServiceMessage>` interface.

For example:

```C#
public class MyServiceConsumer : MonoBehaviour, IServiceConsumer<MyCustomMessageType>
{
    //This method is invoked from the Toolkit on the MainThread.
    public void ConsumeServiceItem(MyCustomMessageType msg, string serviceName){
        //Process the message
    }
}

```

### 2.4.5 Adding custom ServiceMessages

ServiceMessages can be any class implementing the `IServiceMessage` interface.
For example:

```C#
public class MyCustomMessage : IServiceMessage
{
    public byte[] SuperImportantData;
}
```

### 2.4.6 More possibilites

The `ServiceOfferer` structure is built for One-to-Many relationships. Additionally there is the option of using "events" using the `IEventOfferer`, which represents a Many-To-One relationship. A `IEventOfferer` can register itself with a string-id and anyone can trigger the offerer's event.

## 2.4.3 Main Components of the Unity App

### 2.4.3.1 Custom Scripts

These custom scripts are used to handle the demo application itself.

Most noteworth are the follow scripts:

|Name|Description|
|----|-----------|
| ExecutableStampedPosePublisher.cs| This scripts consumes a service (default serivce name it consumes is `"move_base_goal_publishing_service"`) which is a triggering service. Upon messages received, it publishes the Transform of the defined reference to the defined Topic via Ros# |
| MoveBaseTarget.cs | This component implements a TriggerService (which is a normal service sending empty messages). It is supposed to be attached as a Component to the Target-Goal-Pose-Marker in the scene. The script handles the showing/hiding of the Rotation Mode, and does some additional animation. The goal-pose-target is fixed to y-level = 0, so that it always is on the ground level. This script animates the object back to its base location if this is not the case for any reason. |
| Behavior/HighlightOnCollision.cs | This script animates its GameObject if it collides with another GameObject with the correct tag. There are different Behaviours available. For example it can animate an object to bounce up and down. Its use case is (for example) the goal pose object when touching the robot indicating, that the robot reached its goal. |

### 2.4.3.2 Editor

In Unity some folder names are "magic folder names". All scripts, where "Editor" is a directory in its absolute path are compiled into a editor-only-assembly. This folder contains a few custom EditorScripts to make it easier for people to adjust the scene to their use case.

### 2.4.3.3 RosSharp

The RosSharp folder contains the RosSharp plugin. It is the version from [the UWP Ros# Fork](https://www.github.com/EricVoll/ros-sharp.git). This version has been adapted in ways described in [2.3 Ros-Sharp](ROS-Sharp.md)

### 2.4.3.4 Utilities

The Utilities folder contains classes that provide infrastructure. 
This includes:

- The complete Service infrastructure (Toolkit, interface definitions for IServiceOfferer etc.)
- A few commonly used services such as a MessageBoxService, TriggerService etc.
- MessageBoxPrefabs for MR and UI
