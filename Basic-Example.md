Lets show a basic example using the workflow created by the _WorkflowBuilder_ and showed in the section [[Automata Definition via API]]. 

    public static void main( String[] args) {
        Workflow wf = WorkflowBuilder
            .newWorkflow( "testwf", "item")
            .addStartState( "A", "State A" )
            .addState( "B", "State B")
            .addTransition( "From_A_To_B", "A", "B" )
            .addTransition( "From_B_To_A", "B", "A" )
            .addCondition( "From_A_To_B", "return true;" )
            .addAction( "From_A_To_B", "println 'Going to B';" )
            .addAction( "From_B_To_A", "println 'Going back to A';" )
            .build(); 
		
        WorkflowManager manager = new WorkflowManagerImpl();
	
        /* Item creation */	
        Item item = new Item();
        wf.start(item);
		
        /* Workflow context creation */
        WorkflowContext context = new WorkflowContext( item );
	
        /* Follows the first available transition */	
        State state = manager.submit( wf, context );
        System.out.println( state.getDescription() );
		
        /* Follows the next available transition */
        state = manager.submit( wf, context );
        System.out.println( state.getDescription() );
    }

The [_Item_](https://github.com/Inspiredsoft/automata/blob/master/src/test/java/it/inspired/automata/test/builder/Item.java) is a POJO class implementing _WorkItem_ interface. Therefore it has a _state_ String property used to track the object state and managed using the workflow _testwf_.

The code:

    Item item = new Item();
    wf.start(item);

create a new _item_ ad sets the initial state according to the workflow, that is the **A** state.

Then the code:

    WorkflowContext context = new WorkflowContext( item );

create a _context_ that is necessary to manage the item using the workflow manager. 

Finally the code:
    
    State state = manager.submit( wf, context );
    System.out.println( state.getDescription() );

execute a _submit_ to the workflow using the context generated and print the reached status description. 

The _submit_ method find the first applicable transition from the current item state ad _fire_ the transition. A transition is applicable if it has no condition or if the condition is evaluated as _TRUE_. In our case form state **A** we have one transition only (**From_A_To_B**) with condition _return true;_ so the transition is selected and fired. Therefore the associated action is executed and the item land to the state **B**. The consolle shows:

    Going to B <-- printed by the action
    State B    <-- printed by the system out

The last peace of code is similar to the previous one but the current item state is **B** and the only available transition id **From_B_To_A** so the item return to the state **A**. The consolle shows:

    Going back to A  <-- printed by the action
    State A          <-- printed by the system out

# Experiment
Try changing the condition for the transition **From_A_To_B** in order to return always _FALSE_: 

    .addCondition( "From_A_To_B", "return false;" )

in that case the execution generate the following exception:

    Exception in thread "main" java.lang.RuntimeException: No transition allowed for state A in workflow testws