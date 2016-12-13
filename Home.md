Welcome to the homework-4-by-xuyang-duan wiki!
MQTT means Message Queuing Telemetry Transport

MQTT is a messaging protocol developed by IBM. MQTT is designed to support wireless networks with varying levels of latency due to occasional bandwidth constraints or unreliable connections. There are several projects that implement MQTT: Facebook Messenger, Amazon Web Services

1. project objective and what I expect to see.

My goal is to enable my raspberry pi to communicate with other raspberry pi.

MQTT Methods:

Publisher: initial device that writes message to subscriber

The topic: Topics are treated as a hierarchy, using a slash (/) as a separator. This allows sensible arrangement of common themes to be created, much in the same way as a filesystem.

The subscriber: receives message from publisher.

The broker: The counterpart to a MQTT client is the MQTT broker, which is the heart of any publish/subscribe protocol. The broker is primarily responsible for receiving all messages, filtering them, decide who is interested in it and then sending the message to all subscribed clients. 

2. list of components/software needed 

1. Two raspberry pi

2. Two PC

3. The program: puTTy configuration


3. Setup

Open PuTTY

Type cd mosquitto

Type wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key(download the file and saved it into directory)

Type sudo apt-key add mosquitto-repo.gpg.key

Type cd /etc/apt/sources.list.d/

Type sudo wget http://repo.mosquitto.org/debian/mosquitto-jessie.list

Type "Yes" to continue(this step allows us to send and receive message)

Type sudo apt-get install mosquitto git python-pip

There are three steps you need to follow if the broker works.

service mosquitto status

ps -ef | grep mosq

netstat -tln | grep 1883


In order to back to the directory, you need to type cd /home/pi/mosquitto

Type: git clone https://github.com/pradeesi/MQTT_Broker_On_Raspberry_Pi

Type: cd MQTT_Broker_On_Raspberry_Pi(this step allow us to be the publisher or subscriber)

Type: nano  publisher.py

Create a topic

You are able to type message

In order to exit, type CTRL X

Then type yes to save the choice

Type nano subscriber.py. Then, it will back to subscriber.py

Make sure the topic is the same as subscriber, then you can type CTRL X to be continue

If you are allow to communicate with other raspberry pi, type Y to be continue

Type python subscriber.py

Type python publisher.py

Type words to communicate with other device

4. Summary and FAQ

MQTT allows devices to send information about a given topic to a server that functions as an MQTT message broker. The broker then deliver message to those clients that have previously subscribed to the client's topic. Clients can subscribe to a specific level of a topic's hierarchy or use a wildcard character to subscribe to multiple levels.

Does MQTT support security?