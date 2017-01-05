A simple State Machine is the one counting the number of zero in a binary number in order to determining if they are even or odd. The following image shows than kind of machine. It's easy to understand that a 1 received is irrelevant so the state doesn't change while a 0 determines a transition.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/3941297/21674249/1c9e453a-d32d-11e6-9bdb-aab8eac53df3.png" width="400">
</p>

The XML that describe such kind of machine is the following:

    <workflow xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:noNamespaceSchemaLocation="../../main/resources/inspired-fsm.xsd"
            name="zeroRecognition" start="Even" itemName="machine">

        <state name="Even" description="Even number of zero">
            <transition to="Even" name="1" description="Received 1" />
            <transition to="Odd" name="0" description="Received 0" />
        </state>

        <state name="Odd" description="Odd number of zero">
            <transition to="Odd" name="1" description="Received 1" />
            <transition to="Even" name="0" description="Received 0" />
        </state>

    </workflow>

# The Code
The java code that uses this finite state machine can be found in the [_test_](https://github.com/Inspiredsoft/automata/tree/master/src/test/) section of the source code. In particular the class [ZeroRecognition.java](https://github.com/Inspiredsoft/automata/blob/master/src/test/java/it/inspired/automata/test/recognition/ZeroRecognition.java) is the one we are going to describe. 

First of all we create the Workflow Manager and load the XML describing the machine from the path specified:

    /* Load the FSM */
    WorkflowManager manager = new WorkflowManagerImpl();
    Workflow wf = manager.load( new File( FSM_PATH ) );

Then we create the _WorkItem_ holding the state of the machine. For semplicity the ZeroRecognition class itself implements the _WorkItem_ interface. The starting state is set according to the workflow.

    /* Set the initial state */
    ZeroRecognition machine = new ZeroRecognition();
    State state = wf.start( machine );

Then we create the _WorkflowContext_ using the machine as item: 

    /* Create context */
    WorkflowContext context = new WorkflowContext( machine );
		
Finally we loop throughout the binary sequence using each digit (0/1) as transition name: 
    
    for ( int i = 0; i < SEQUENCE.length(); i++ ) {
        state = manager.fire( state, String.valueOf( SEQUENCE.charAt( i ) ), context );
    }
    System.out.println( machine.state + ": " + state.getDescription() );

# Test
Change the string **SEQUENCE** to experiment different output.