These are the types of gauges/ meters available,

Analog,
1. Fixed Gauge
2. Speed Gauge
3. RPM Gauge
4. Gas Gauge
5. Mileage Gauge/ Odometer

Digital,
1. Mileage Gauge/ Odometer
5. Gear Meter

// this section is common for all
You can have as many of these gauges/ meters as you want. For analog gauges, - Place the node at the pivot point of the analog fuel gauge where the needle should rotate. Ensure the pivot/origin is properly aligned so that rotation visually sweeps from Empty to Full. You can have more dummies by adding 1, 2,3, 4 etc at the end. Ex The dummy can have names like `x_gauge_fixed1, x_gauge_fixed2, x_gauge_fixed3...`



1. Fixed Gauge `x_gauge_fixed`
This is a dummy gauge. It will just pick a random value (can be configured though JSON too) and stay there. There will be a random value for each vehicle or if you use JSON you can set each gauge to a particular value too.


JSON Example
```json
{
"x_gauge_fixed1" : {
"angle": 70,
},
}
```


2. Speed Gauge `x_sm`
This one is for displaying the speed of the vehicle. Simple as that. 


