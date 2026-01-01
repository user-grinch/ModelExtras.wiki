These are the types of gauges/ meters available,

Analog,
1. Fixed Gauge
2. Speed Gauge
3. RPM Gauge
4. Gas Gauge
5. Mileage Gauge/ Odometer

Digital,
1. Mileage Gauge/ Odometer
5. Gear Indicator

// this section is common for all
You can have as many of these gauges/ meters as you want. For analog gauges, - Place the node at the pivot point of the analog fuel gauge where the needle should rotate. Ensure the pivot/origin is properly aligned so that rotation visually sweeps from Empty to Full. You can have more dummies by adding 1, 2,3, 4 etc at the end. Ex The dummy can have names like `x_gauge_fixed1, x_gauge_fixed2, x_gauge_fixed3...` For analog meters the nodes should be the needles. Position the needle at the value 0 in your gauge/ meter. As alwys JSONC files go here Path: ModelExtras/data/<model_id or model_name>.jsonc
📌 Example File: ModelExtras/data/522.jsonc (for model_ID 522)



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

![](https://i.ibb.co/wJz3wJ7/speedometer.png)<br/><br/>
2. Speed Gauge `x_sm`
This one is for displaying the speed of the vehicle. Simple as that. 
```json
{
    "x_sm2": {
        "maxspeed": 100.0,
        "maxrotation": 100.0,
        "kph": true
    }
}
```

3. RPM Gauge `x_rpm`
This one is for displaying the engine RPM (Revolutions per minute). This isn't a real calculation but an estimation of it
```json
{
    "x_rpm3": {
        "maxrpm": 100.0,
        "maxrotation": 100.0,
    }
}
```

4. Turbo Gauge `x_tm`
This one is for displaying the real-time turbo of a vehicle. This isn't a real calculation but an estimation of it
```json
{
    "x_tm4": {
        "maxturbo": 100.0,
        "maxrotation": 100.0,
    }
}
```

5. Gear Indicator `x_gearmeter`
This is a digital meter that displays the current vehicle gear. This is a digital variant that works based on textures. To implement this, create a parent object named x_gearmeter and add numbered child nodes representing each gear. The nodes should be named sequentially (0, 1, 2, 3, 4, 5...) and have textures with corresponding numbered texts assigned.

x_gearmeter
├── 0 (Texture: "0")
├── 1 (Texture: "1")
├── 2 (Texture: "2")
├── 3 (Texture: "3")
├── 4 (Texture: "4")
├── 5 (Texture: "5")





