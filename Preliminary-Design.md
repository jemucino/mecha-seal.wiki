## Getting the ball rolling

The basic design of the mecha-seal was inspired by a DIY robot kit my parents got me as a chlid. While not capable of blancing on its two wheels, this little robot displayed four basic behaviors: random movement with collision avoidance, photovore (light seeking), photophobe (light avoiding), and right-hand-rule maze solving.

[[images/kit_details.jpg]]

In fact, I was able to find it in a box of old things and it seemed like scavenging some components from it was a good place to start. The built-in PIC12C505 microcontroller came pre-programmed with the aforementioned behaviors, and the PCB included a 24 pin DIP socket and serial programming cable connector to allow for upgrades using a [BASIC Stamp 2 module](https://www.digikey.com/products/en?mpart=BS2-IC&v=149). However, given that the price of microcontroller boards has decreased significantly over the past few years thanks to platforms like Arduino, it seemed best not to waste too much time figuring out how to interface with the electronics, and I decided to re-use only the drivetrain components.

[[images/motors_gears_wheels.jpg|height=600px]]

## Laying down a foundation

A couple of years ago I built a [RepRap](http://reprap.org/), and to date I haven't printed nearly as many things as I convinced myself that I would be printing when I decided to buy the kit. That fact alone is enough to make me want to use it as much as possible in this project, but the fact of the matter is that, as far as time and cost are concerned, 3-D printing structural components for the mecha-seal is a good way to go.

[[images/rep-rap.jpg|height=600px]]

With that in mind I set myself to the task of [designing the main structure](Structures#Main_structure) for the mecha-seal as a 3-D printed component. One of the benefits of using the drivetrain from the old robot kit was the fact that I already had a template for the drivetrain mounting structure. The rest of the structure needed to account for mounting the power and electronics components. Not having the slightest clue what the electronics for the mecha-seal were going to end up looking like, I opted for adding mounting holes for a [750 hole protoboard from RadioShack](https://www.radioshack.com/products/grid-style-pc-board-750-holes). Similarly unsure about the power requirements of the finished product, I decided to forgo a battery specific mounting hole solution in favor of Velcro for flexibility.

[[images/chassis_2.0.jpg|height=600px]]

## Going from there

TBD