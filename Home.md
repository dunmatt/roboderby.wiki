Welcome to the roboderby wiki!  Here's an email from Seth that outlines where I'm going to start:

To do:

write the rules (draft follows, but I'm totally not attached if you want to change things)
build a ring (design is complete, walls optional)
recruit collaborators
write example code for zumobot
make PCBs with: 8xRGB & 8xIR led, microcontroller, zigbee socket, connection to zumobot
test cameras
write vision system

My availability is likely to be limited until May 17th.

Autonomous Robo-Derby

1) Summary - Two teams of <3-5> robots compete on an oval track. Each team will have one leader, and the leader which completes the most laps will be the winner. <the rules of actual derby are more complicated. probably we should fix the rules only after some play testing with robots>

2) Match format
Starting positions
Starting signal
Rules of competition
End conditions
Determination of winner
3) Track 
the track is an oval, laminate covered plywood or similar
2.4m x 1.2m oval with semicircular ends and straight segments on the sides.
1.3m long x  100mm wide oval cut from the inside.
Color is black, with a 25mm white margin on both the inside and outside edge.

4) Robot
Must fit within a 100mm x 100mm square tube when the match begins
Must fit within a 250mm diameter round tube at all times
Must weigh 500 grams or less
May not separate into multiple pieces
Jamming devices, such as IR LEDs intended to saturate the opponents IR sensors, are not allowed.
Parts that could break or damage the ring are not allowed. Do not use parts that are intended to damage the opponents robot or it's operator. Normal pushes and bangs are not considered intent to damage.
Devices that can store liquid, powder, gas or other substances for throwing at the opponent are not allowed.
Any flaming devices are not allowed.
Devices that throw things at your opponent are not allowed.
Sticky substances to improve traction are not allowed. Tires and other components of the robot in contact with the ring must not be able to pick up and hold a standard 3"x5" index card for more than two seconds.
Devices to increase down force, such as a vacuum pump or magnets, are not allowed. 
All edges, including but not limited to the front scoop, must not be sharp enough to scratch or damage the ring, other robots, or players. Judges or competition officials may require edges that they deem too sharp to be covered with a piece of tape.
5) Vision System
Mechanical interface of robot backpack
Electrical interface to backpack: TTL serial, voltage, baud
Software interface: robotNumber, X, Y, theta. ASCII or binary?
Refresh rate / latency
