Stage 1 Design Document 

Allocation of cloud jobs for cost-effective resource utilisation in distributed systems

Group members
•	Matthew Long (45154929)
•	Siobhan O’Malley (45167648)

Introduction: What this project is about focusing on stage 1
The project is aims to mimic a real life scenario about cloud computing. The assignment regards scheduling many jobs, all which require different CPU power, run times, memory and different storage. Depending on our resources we need to schedule jobs to be done efficiently in terms of time and cost, ideally completed quickly and cheaply. Servers come in numerous types, the scheduler algorithm will receive the jobs which need to be completed and they will need to decide which server will complete which job and in which order the jobs will be completed in. 
Stage one mainly focused on implementing an allToLargest algorithm which sends all the jobs to the largest available server for completion. Once servers have jobs assigned and are in the process of completing them they are inactive and the next jobs will be queued.

System overview: a high-level description of the system (both client-side simulator and server-side simulator with the focus being your client-side simulator) including design philosophy, considerations, and constraints.
For this project a discrete event simulator (DES) is used, this DES server listens via a socket and communicated with the client. Once the client is connected and authenticated, the server sends an XML file containing specifications of the servers. Next the server sends information about a job and awaits a reply from the client outlining the scheduling decision for this job. This step is repeated until all jobs have been scheduled. 
Our design philosophy for stage one consists of four major components; socket programming for connection with the server, XML parser and Server class to store server configurations, code to identify vital job specifications, and a scheduling algorithm.
Our scheduling algorithm for this stage implements an allToLargest approach. Once the program had stored the configurations for all of the servers, our algorithm went through each server and determined the largest server based upon which had the highest core count. Then it deduced how many servers of this type were available. Jobs were then allocated to these servers only, until all jobs were scheduled. 
This scheduling algorithm had minimal considerations and constraints due to the basic nature of an allToLargest algorithm. The main considerations were which server type was the largest, how many of these server types there are, and if the simulator had any more jobs to schedule. 

System architecture: description of the system including components/functions of the system and their design and functionalities; preferably, with a figure showing these components and their relationships (this figure may be in System overview).
Server Class: creates instances of objects of custom type ‘Server’ that has 7 attributes; type, limit, bootup time, rate, core count, memory, and disk. This class includes getters, setters, and a constructor to create objects. 
ReadXMLFile Class: reads and parses an XML file at a specified path. Each server and its configurations is parsed into an object of custom type ‘Server’, which is added into an array list for the client class to use. 
Client Class: handles all interactions with the server simulation and the scheduling algorithm. 
•	Main function – establishes connection with the server via socket programming, calls writeToServer and readFromServer functions to communicate with the server. Calls upon the parseSystemXML function in the ReadXMLFile class with the location of system.xml. Communicates scheduling decisions to the server. 
•	writeToServer function – uses inbuilt functions PrintWriter and OutputStream to write messages to the server
•	readFromServer function – uses inbuilt functions InputStreamReader and BufferedReader to read messages from the server
•	findLargest function – compares the core count size of all the servers in the array list and returns the name of the largest server type 

Implementation details: a brief description of any implementation-specific information including technologies, techniques, software libraries, and data structures used. How each of the components/functions of your simulator is implemented including who is in charge of which function(s) and how they have led the design and development.
Implementation needs:
•	Class files:
o	Client.java
o	Server.java
o	ReadXMLFile.java 
•	Libraries needed for implementation:
o	Java.io
o	Java.net
o	Java.util
o	Javax.xml.parsers
o	Org.w3c.dom
o	org.xml.sax.SAXException
•	Techniques:
o	Server side run with ‘-n’

Matthew’s responsibilities: 
•	Structure of Client class:
o	writeToServer
o	readFromServer
o	interaction structure with server (e.g. sending “HELO”, “AUTH” etc.)
•	Server class
o	Getters
o	Setters
o	Constructor

Siobhan’s responsibilities:
•	Specifics in Client class:
o	Implementation of allToLargest algorithm
o	Extracting job Id’s
o	Extracting server configurations
•	ReadXMLFile class
•	Testing and fine tuning of code

Shared responsibilities:
•	Design of allToLargest algorithm 
•	Design Document
