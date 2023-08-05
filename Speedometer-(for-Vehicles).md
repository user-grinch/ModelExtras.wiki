**Speedometer** shows the speed of the vehicle on the dashboard. It rotates the needle in the `Y axis`. 
<br/><br/>![](https://i.ibb.co/wJz3wJ7/speedometer.png)<br/><br/>

To adapt your model name the needle `x_sm`. Position the needle to point to **0**. Then you need to pass the max speed and the rotation to point to the max speed. Like this, `x_sm_m<max_speed>r<max_speed_rot>` By default **100** is used for both.

The calculation is done in mph. To change to kph add `_kph` to the name;
