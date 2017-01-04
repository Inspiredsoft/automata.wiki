A specific _WorkflowBuilder_ class is provided by the framework to create a Workflow instance. The following code snippet shows how the builder can be used:

    Workflow wf = WorkflowBuilder
        .newWorkflow( "test", "item" )
        .addStartState( "A", "State A" )
        .addState( "B", "State B")
        .addTransition( "From_A_To_B", "A", "B" )
        .addTransition( "From_B_To_A", "B", "A" )
        .addCondition( "From_A_To_B", "return true;" )
        .addAction( "From_A_To_B", "println 'Going to B';" )
        .addAction( "From_B_To_A", "println 'Going back to A';" )
        .build();