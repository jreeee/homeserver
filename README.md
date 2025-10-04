# homeservering

documenting my home server shenanigans

## goal

i want to have a small local low power server solution to stream my media to my various pc-clients.

## hardware

while i thought about using an ARM-based solution, old x86 thin-clients are suprisingly cheap these days and offer a lot more expansion options while providing a more complete package.

ultimately i decided on an **Fujitsu Futro S930** with a Quad Core low power AMD CPU and 4GB RAM and 16GB flash. if needed i can upgrade the RAM to 16GB, but i don't plan on really pushing it that much. the 16GB flash might present a greater challenge but we'll see.

Then i made the first mistake: _not properly checking the [specs](https://trofosila.github.io/assets/Manual_D3313.pdf)_

i looked at the pictures an was like "nice, pcie. i can slot a SATA-extension card in there and get my media storage that way"

problem being, that you need a riser for the pcie slot due to the layout of the case. so i bought the riser (for the S920/S940) and a pcie to 4x6G SATA card.

looking back, i am very certain that i could have used a mini PCIe to SATA adapter that costs less than the PCIe card and completely omits the riser. 

<details>
  <summary>one of those thingies</summary>

  ![](imgs/mini-pcie-2-sata.png)

</details>

oh, and i accidentally bought the sata 3G not the SATA 6G card because... idk


small annoyances and 15 bucks i could've spent on something else.

anyways, overall it's not too bad. throw in a usb header to SATA power cable, which i didn't knew existed prior

<details>
  <summary>look at this goofball</summary>

  ![](imgs/goofy-cable.png)

</details>

and the total is roughly 70Eur, including shipping.

Item | Price | Total
:--- | :----: | :---:
S930 | 29 | 29
PCIe Riser | 15 | 44
PCIe 2 SATA | 18 | 62
USB 2 SATA | 8 | 70

i plan to populate the SATA ports with one 2TB SSD for now and expand as needed. this'll add roughly 100 bucks because here i don't really want to go used. backup strategy for now: none lol

## software

i want to keep everything as lightweight as possible with _some_ comfort. 

for the OS i want to go with alpine, might look into hardening it more, and the rest is managed via openrc and ultimately docker.

since the primary use will be media streaming, i'll need a container for jellyfin which then gets access to the SATA SSD and wireguard if i access it from outside my LAN.

other than that, i don't expect there to be much to configure, except for my router maybe.
