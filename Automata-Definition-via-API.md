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

The workflow created is named _test_ and has two states (**A** and **B**) and two transition: one from **A** to **B** and the second one from **B** to **A**. The transition from **A** to **B** has a condition which is always evaluated as _TRUE_ (_return true;_). Both the transition have an action that print a specialized message (_println '...';_).