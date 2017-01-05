In this section we experiments a finite state machine having a script action associated to a transition. One again the example code can be found in the [_test_](https://github.com/Inspiredsoft/automata/tree/master/src/test) section of the source code. The machine is described by the following XML and as you can see an action is define every time the door is opened or closed.

    <workflow xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:noNamespaceSchemaLocation="../../main/resources/inspired-fsm.xsd"
            name="automaticDoorSystem" start="Closed" itemName="door">

        <state name="Closed" description="Closed door">
            <transition to="Opened" name="open" description="Open the door">
                <action>
                    door.ringBell = true;
                </action>
            </transition>
        </state>

        <state name="Opened" description="Open door">
            <transition to="Closed" name="close" description="Close the door">
                <action>
                    door.ringBell = false;
                </action>
            </transition>
        </state>

    </workflow>

# The Code
The class [AutomaticDoor.java](https://github.com/Inspiredsoft/automata/blob/master/src/test/java/it/inspired/automata/test/ads/AutomaticDoor.java) uses this machine implementing a test case in the _main()_ method in that way:

Firs of all we declare the _WorkflowManager_ using the implementation _ClasspathWorkflowManager_ that loads all the XML in the class path having _.fsm.xml_ as suffix.

    /* Load all the FSM in the classpath */
    WorkflowManager manager = new ClasspathWorkflowManager(); 

Then we have to get the workflow we want to use through the _getWorkflow()_ method of the manager and specifying the name of the workflow declared in the XML (automaticDoorSystem). As usual the we set te status of the door to the default state.

    /* Set the initial state */
    AutomaticDoor door = new AutomaticDoor();
    Workflow wf = manager.getWorkflow( "automaticDoorSystem" );
    State state = wf.start( door );

    /* Create context */
    WorkflowContext context = new WorkflowContext( door );

Finally we open and close the door and ring the bell if required:

    /* Open door signal */
    Transition openTransition = state.getTransition( "open" );
    state = manager.fire( openTransition, context );
    ring( door );
		
    /* Close door signal */
    Transition closeTransition = state.getTransition( "close" );
    state = manager.fire( closeTransition, context );
    ring( door );

