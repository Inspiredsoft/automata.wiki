Finally we present a more complex example showing a real case where a finite stame machine can be user proficiently. The use case analyzed is a Purchase Order managed through a process described in the following image:

![po](https://cloud.githubusercontent.com/assets/3941297/21686825/1755c28a-d367-11e6-95bc-1ba980bc5de1.png)

The XML file [purchase-order.fsm.xml](https://github.com/Inspiredsoft/automata/blob/master/src/test/resources/purchase-order.fsm.xml) representing the automaton is located, as usual, in the folder [test/recourses](https://github.com/Inspiredsoft/automata/tree/master/src/test/resources) of the source code. According to the workflow whenever an order is created it is **automatically** approved or denied based on the estimated cost.