RPM meter shows your vehicle RPM on the dashboard. It's analog and the needle rotates on the **Y** axis. This is not an actual RPM of the vehicle but rather a fake representation of it.

![](https://i.ibb.co/4gygx0D/68747470733a2f2f692e6962622e636f2f774a7a33774a372f73706565646f6d657465722e706e67.png)

To adapt your model name the needle `fc_rpm`. Position the needle to point to **0**. Then you need to pass max rpm and the rotation to point to the max speed. Like this, `fc_sm_m(max_speed)r(max_speed_rot)` By default **100** is used for both.. 


