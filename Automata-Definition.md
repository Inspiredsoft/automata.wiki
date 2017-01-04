The definition of the automata is done using a XML file conform to the XML-Schema _inspired-fsm.xsd_ that can be found in the project. Note that in the documentation and in the implementation of the framework we use the term Workflow that is more general than Automata. This is a deliberate chose due to the fact that the term workflow is most known.

A basic example XML for an automata is:

    <workflow xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:noNamespaceSchemaLocation="../../main/resources/inspired-fsm.xsd"
            name="WORKFLOW_NAME" 
            start="FIRST_SPET_NAME" 
            itemName="ITEM_NAME">
        <state 
                name="STEP_NAME" 
                description="STEP_DESCRIPTION">
            <transition 
                    to="STEP_NAME" 
                    name="NAME_OF_THE_TRANSITION" 
                    description="DESCRIPTION">
                <condition>
                    GROOVY SCRIPT	
                </condition>
                <action>
                    GROOVY SCRIPT
                </action>
             </transition>
        </state>
        ....
    </workflow>	


The first tag is the <workflow> tag having the attribute:
* _name_: the name of the workflow (should be unique over all the automata);
* _start_: the name of the first step of the workflow;
* _itemName_: the name of the workflow item referenced in the groovy script (optional). If not defined the item name is simply _item_.
