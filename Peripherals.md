Each peripheral (excluding some) has a list. For example:
`"joysticks":[{port:0}]`
This concept allows you to use more than one of that peripheral, even if it's redundant to use more than one.
## Structure
A peripheral (once again, excluding some) has a basic structure: a `port`, and a `name`. The port is used in the robot to identify which port the peripheral it's connected to. The `name`, however, isn't used in the robot; it's just the name of the variable.

There are some naming limitations, though. You can't start a name with a number, as this will create errors with java.
## Special Peripherals
There are unique peripherals that you cannot create more than one of. The first one is `camera`.

`camera` has a more basic structure: `resx` and `resy`.

![Diagram. Photo credit: Fifty Flowers](https://i.imgur.com/TXi1LTM.jpg)

Photo credit: [Fifty Flowers](https://www.fiftyflowers.com/product/purple-passion-dahlia-flower.htm)
