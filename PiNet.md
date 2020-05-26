# What is PiNet?
PiNet is a class from the pinet.py module of the net package and is intended to facilitate and simplify the task of sending information from one computer to another within the car. As the name suggests, this component of the net library is intended to send data between to Raspberry Pis (or two desktop computers in general) while the other components like ArduinoNet and CANBusNet are meant to communicate with a different device and a computer. The primary goal of PiNet is to abstract the processes of sending and receiving data into simple methods while maintaining reliability, a standardized data format, and overall program performance. This document intends to outline everything you need to know about PiNet to make the most of it.
# How does PiNet work?
As mentioned above, the primary goals of this class are to promote an abstract, robust, and high-performance networking interface for the car's main computers. As such, PiNet makes use of sockets and threads in close conjunction with each network connection being handled on a separate thread to avoid blocking application code and each other. In order to facilitate this, it was necessary to split the incoming and outgoing data operations onto separate threads, leading to the response key system that will be described further below. In addition to this, as directed network requests often require a server-client relationship, the class can be initialized in a separate mode for both roles. It is intended for the car's systems computer to instantiate a server while separate computers, such as those serving the UI, will act as clients.
## Data Format
As the amount of data expected to be handled by PiNet is relatively low and to ease debugging efforts as the car project progresses, PiNet automatically converts information to and from JSON format for transmission. Although somewhat opaque to the users of PiNet, the format of these JSON messages is as follows:
Data transmission occurs in one of three types, each consisting of a dictionary with several keys within:
* Messages - A unidirectional update or notice that can be sent by servers or clients to make the peer aware of something:
`"{"type": "msg", "msg": msg: str}"`

# Using PiNet in Practice
## Server
## Clients