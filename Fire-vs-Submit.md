The WorkflowManager has two distinct method allowing the state of the object to transit from the current state to the next one: _fire_ or _submit_:

* _**fire**_: require the transition _T_ to fire and it is always executed even if there is a condition on _T_ that can be evaluated to _FALSE_. In other world the condition are not evaluated at all;

* _**submit**_: does't require any transition since the transition fired is selected evaluating the condition associated to all the transition defined from the current state (no condition means always allowed). The firs transition _T_ evaluated to _TRUE_ is fired. If no transition is allowed an exception is reported.
