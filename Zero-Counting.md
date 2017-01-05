A simple State Machine is the one counting the number of zero in a binary number in order to determining if they are even or odd. The following image shows than kind of machine. It's easy to understand that a 1 received is irrelevant so the state doesn't change while a 0 determines a transition.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/3941297/21674249/1c9e453a-d32d-11e6-9bdb-aab8eac53df3.png" width="400">
</p>

The XML that describe such kind of machine is the following:

    <workflow xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:noNamespaceSchemaLocation="../../main/resources/inspired-fsm.xsd"
            name="zeroRecognition" start="Even" itemName="machine">

        <state name="Even" description="Even number of zero">
            <transition to="Even" name="1" description="Received 1" />
            <transition to="Odd" name="0" description="Received 0" />
        </state>

        <state name="Odd" description="Odd number of zero">
            <transition to="Odd" name="1" description="Received 1" />
            <transition to="Even" name="0" description="Received 0" />
        </state>

    </workflow>
