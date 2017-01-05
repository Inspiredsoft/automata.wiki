Finally we present a more complex example showing a real case where a finite stame machine can be user proficiently. The use case analyzed is a Purchase Order managed through a process described in the following image:

![po](https://cloud.githubusercontent.com/assets/3941297/21686825/1755c28a-d367-11e6-95bc-1ba980bc5de1.png)

The XML file [purchase-order.fsm.xml](https://github.com/Inspiredsoft/automata/blob/master/src/test/resources/purchase-order.fsm.xml) representing the automaton is located, as usual, in the folder [test/recourses](https://github.com/Inspiredsoft/automata/tree/master/src/test/resources) of the source code. According to the workflow whenever an order is created it is **automatically** approved or denied based on the estimated cost. 

# Extended Workflow Item
In this example the [Order](https://github.com/Inspiredsoft/automata/blob/master/src/test/java/it/inspired/automata/test/po/model/Order.java) class implements the interface [ExtendedWorkItem](https://github.com/Inspiredsoft/automata/blob/master/src/main/java/it/inspired/automata/model/ExtendedWorkItem.java). This interface declares an additional method _getHistories()_ returning all the transition of the order. A single transition is registered through an object of type [OrderHistory](https://github.com/Inspiredsoft/automata/blob/master/src/test/java/it/inspired/automata/test/po/model/OrderHistory.java) that extends the interface [Historyitem](https://github.com/Inspiredsoft/automata/blob/master/src/main/java/it/inspired/automata/model/HistoryItem.java).

So the Order class is declared as follows:

    public class Order implements ExtendedWorkItem<OrderHistory> {
        private String item;			// Item to order
        private Integer number;			// Approval number
        private String note;			// Note
        private Date approvalDate;		// Approval date
        private Date cancelDate;		// Cancel date
        private Date processDate;		// Procedd date
        private BigDecimal paid;		// Total paid for the order
	
        /* Inherited from ExtendedWorkItem */
        private String state;        // State of the order
        private Date stateTime;	    // Starting date of the state
        private List<OrderHistory> histories = new ArrayList<OrderHistory>(); 	// The history of the item 

        /* getter and setter */
    }

# Approve or Deny
Suppose we have loaded the workflow:

    WorkflowManager workflowManager = new ClasspathWorkflowManager();
    Workflow poWorkFlow = workflowManager.getWorkflow( "purchaseOrder" );

the actions to perform the automation described above are:

    /* Generate an new order for a new MacBookPro and the required budget */
    Order order = new Order("MacBook Pro");
    Budget budget = new Budget( 5 );

then we have to create the workflow context and sets the object:

    WorkflowContext workFlowContext = new WorkflowContext( order );
    workFlowContext.setAttribute( "budget", budget );

finally we start the workflow and submitting to fire the automatic transaction:

    poWorkFlow.start( order );
    workflowManager.submit( poWorkFlow, workFlowContext );

Since we have overridden the _toString()_ method of the entities Order and OrderHistory we can print the state information of the order:

    System.out.println( order );
    System.out.println( order.getHistories().get(0) );

and the output in the consolle is:

    Order for MacBook Pro approved in date 05/01/2017 05:37:35 with number 95436
    CREATED from 05/01/2017 05:37:33 to 05/01/2017 05:37:35

The order is landed in the approval state according to the conditions associated to the transitions _**approve**_ and _**deny**_:

    <transition to="APPROVED" name="approve" description="Approve order">
        <condition>
            <![CDATA[
                return budget.value < 10;
            ]]>
        </condition>
        <action>
            order.number = (int)(Math.random()*100000);
            order.approvalDate = new Date();
        </action>
    </transition>
    <transition to="DENIED" name="deny" description="Deny order">
        <condition>
            <![CDATA[
                return budget.value >= 10;
            ]]>
        </condition>
        <action>
            order.note ='Order denied';
            order.cancelDate = new Date();
        </action>
    </transition>

The approval date and the order number is generate by the action script associated to the _**approve**_ transition. Try changing the budget to 15 to have a different output.

# Process or Cancel
These transitions are executed by a user. As the purchasing department bought the item the user can fire the action _**process**_ or if they couldn't bought it the can fire _**calcel**_. The application can obtain the status of the order and retrieve the transitions allowed (_getTransitions()_) in order to show them to the user (for instance using a button for each transition). In our case we print them on the consolle:

    State state = poWorkFlow.getCurrentState( order );
    System.out.println("Transitions from state " + state.getName() + ": " + state.getTransitions() );

The output will be:

    Transition from state APPROVED: [Process order (process: APPROVED -> PROCESSED), Calcel order (cancel: APPROVED -> CANCELLED)]

If the user wants to process the order an _invoce_ is needed by the workflow so we have to set it on the workflow context. Then we can fire the transition:

    workFlowContext.setAttribute( "invoice", new Invoice( order, BigDecimal.TEN ) );
    state = workflowManager.fire( state, "process", workFlowContext );

Finally we can show the history of the order using the following code:

    for ( OrderHistory history : order.getHistories() ) {
        System.out.println( history );
    }

generating the output:

    CREATED from 05/01/2017 06:01:21 to 05/01/2017 06:01:26
    APPROVED from 05/01/2017 06:01:26 to 05/01/2017 06:01:31