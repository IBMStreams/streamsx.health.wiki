(Draft)

#  Set up Streams Studio

1.  Start Streams Studio
1.  Window -> Preferences
1.  Java -> Build Path -> Classpath Variables
1.  New...
1.  Name:  STREAMS_JAVA_FUNCTIONAL_API
1.  PATH: <Streams Install>/toolkits/com.ibm.streamsx.topology/lib/com.ibm.streamsx.topology.jar
1.  In Streams Studio, make sure the following toolkits are available as Toolkit Locations:
    * com.ibm.streamsx.json
    * com.ibm.streamsx.topology
    * com.ibm.streamsx.messaging
    * com.ibm.streamsx.inet version 2.7 and up

#  Import projects into workspace

1.  git clone https://github.com/IBMStreams/streamsx.health.git
1.  File -> Import -> General -> Existing Projects into Workspace

