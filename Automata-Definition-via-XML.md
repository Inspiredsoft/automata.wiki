The definition of the automata is done using a XML file conform to the XML-Schema _inspired-fsm.xsd_ that can be found in the project. Note that in the documentation and in the implementation of the framework we use the term Workflow that is more general than Automata. This is a deliberate chose due to the fact that the term workflow is most known.

A basic example XML for an automata is:

    <workflow xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:noNamespaceSchemaLocation="../../main/resources/inspired-fsm.xsd"
            name="WORKFLOW_NAME" 
            start="FIRST_STATE_NAME" 
            itemName="ITEM_NAME">
        <state 
                name="STATE_NAME" 
                description="STATE_DESCRIPTION">
            <transition 
                    to="STATE_NAME" 
                    name="NAME_OF_THE_TRANSITION" 
                    description="DESCRIPTION_OF_THE_TRANSITION">
                <condition>
                    GROOVY SCRIPT	
                </condition>
                <action>
                    GROOVY SCRIPT
                </action>
                <action>
                    GROOVY SCRIPT
                </action>
             </transition>
             ....
        </state>
        ....
    </workflow>	


The root tag in the XML is the _**workflow**_ tag having the attributes:
* _name_: the name of the workflow (should be unique over all the automata);
* _start_: the name of the first step of the workflow;
* _itemName_: the name of the workflow item referenced in the groovy script (optional). If not defined the item name is simply _item_.

A Workflow can define one or more State using the _**state**_ tag, having as attributes:
* _name_: the name of the state;
* _description_: description of the state (optional).

A State can have one or more Transition to other automata State (unless it is a final state). Transitions are defined using a _**transition**_ tag, having as attributes:
* _name_: the transition name (must be unique inside a state);
* _to_: the state reached by the transition;
* _description_: the description of the transition (optional).

A Transition can have one condition for its execution (_**condition**_ tag) and one or more action to execute if the transition is fired (_**action**_ tag). Condition and Actions are simple groovy script but the condition script should always return a boolean result. 

Three XML workflow definition can be found in the [resource section](https://github.com/Inspiredsoft/automata/tree/master/src/test/resources) of the test folder. These three workflow are used in the example source code provided in framework and discussed in the other section of the wiki.