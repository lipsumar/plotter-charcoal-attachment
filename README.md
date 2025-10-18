# Plotter charcoal attachment

I made this plotter attachment to be able to use charcoal sticks.

The main challenge was to allow the charcoal to "consume", ie to get smaller as the drawing goes. To achieve this, this attachment will completely drop the stick when "pen down", then lift it up when "pen up". The use of gears allows to pick up the charcoal at any length.

![Full assembly](./docs/full-assembly.png)

I suggest to add weight to the traveling piece ([car](./stl/car.stl)), so there is a bit of pressure on the charcoal.

![video](./docs/video.gif)

You can find the STL files in the [`stl`](./stl) folder.

## Assembly

The cap should be glued to the car (i originally wanted that part detachable, but later found out it's as easy to remove the full car when changing the charcoal).

You'll need to use small [spacers](./stl/spacer.stl) glued to the back of the plate to mount a M90S servo.

Finally, add a piece of rigid wire to connect the servo and car. The wire should _not_ touch the car in the "pen down" position, and lift it up in the "pen up" position.
