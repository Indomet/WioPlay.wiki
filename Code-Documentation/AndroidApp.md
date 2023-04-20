* In this page, documentation about the classes, code algorithms and design patterns used can be found

# BrokerConnection.java
## Fields
* `public static final String SUB_TOPIC` : A string variable that is used to subscribe to a topic. It is also used to check if the topic of the a message that has arrived to check that it is the topic we are subscribed to.
* ` private static final String LOCAL_HOST` : A string that is used to define the host connection that the broker needs to connect to
* ` private static final String MQTT_SERVER` : A string that is used to connect to a server when using the PAHO eclipse library to establish a connection to the broker.
* `public static final String CLIENT_ID` : A string that the broker uses to route messages to when they subscribe to a topic. Moreover, the broker can resume sessions using the client ID if the client disconnects then reconnects
* `public static final int QOS = 0;` : QOS stands for quality of service. When the QOS is 0 it is the lowest level of QoS and it means that the message will be delivered at most once, without any guarantee of successful delivery. It is suitable to use as message delivery is not crticial in the case of the phone receiving messages.
* `private boolean isConnected = false;` : A boolean that indicates if the phone is connected to the broker or not. Initially it starts as false since the app starts at a disconnected state from the broker.
* `Context context` : The context is useful to pass on information within the app. Here the context we get from the MainActivity.java that will be in turn passed to MQTTClient.
* `private MqttClient mqttClient;` : This is the client that will attempt to connect to the broker.
The relation is a composition as some methods will be used elsewhere in BrokerConnection.

## Constructor
`public BrokerConnection(Context context){
        this.context = context;
        mqttClient = new MqttClient(context, MQTT_SERVER, CLIENT_ID);
        connectToMqttBroker();
    }`
* Here we create the MQTTClient object by giving it the server it will be connected to and its ID.
Note that upon creating a brokerConnection object, it will immediately attempt to connect to the broker.

## Methods
`public void connectToMqttBroker()`
* This method will attempt to connect the mqttclient to the broker by calling the mqttclient.connect method. Then we use the interface IMqttActionListener where we define actions of what happens onSuccess, onFailure, when the connection is lost and when a message arrives.
onSuccess and onFailure we just display a toast message letting the user know they are connected or not.
- messageArrived checks if the messages topic is equal to the topic the client is subscribed to.
TODO: Define logic for what to do with the message

### Observer design pattern
The observer design pattern allows to notify other classes when an action happens in the BrokerConnection class. In our case, we want to notify the WorkoutFragment that we got a calorie calculation such that we can update elements in that fragment 
This is acomplished by using `public interface MessageListener` and the attribute `private MessageListener messageListener;` and finally the setter `public void setMessageListener(MessageListener messageListener)`

**_How it works:_** If we want to get notified, all we have to do is declare a broker instance, implement the interface class and use the setter method provided. Thereby the other class must now provide an implementation of what happens when we recevie  amessage in the broker. The message is sent in this line of code `if(messageListener!=null){
                            messageListener.onMessageArrived(messageMQTT);
                        }` Where we use the declared instance that was set and we execute the implementation of onMessageArrived in that class.

