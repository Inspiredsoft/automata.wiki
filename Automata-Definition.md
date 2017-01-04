The definition of the automata is done using a XML file conform to the XML-Schema _inspired-fsm.xsd_ that can be found in the project. A basic example XML for an automata is:

    <workflow xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:noNamespaceSchemaLocation="../../main/resources/inspired-fsm.xsd"
	name="WORKFLOW_NAME" start="FIRST_SPET_NAME" itemName="ITEM_NAME">

	<state name="STEP_NAME" description="STEP_DESCRIPTION">
	    <transition to="STEP_NAME" name="NAME_OF_THE_TRANSITION" description="DESCRIPTION">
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
