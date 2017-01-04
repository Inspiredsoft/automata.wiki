Lets show a first example using the workflow created by the _WorkflowBuilder_ and showed in the section [[Automata Definition via API]]. 

    public static void main( String[] args) {
        Workflow wf = WorkflowBuilder
            .newWorkflow( "test", "item")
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