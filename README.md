![RouteLab 4 — MUX and DEMUX](assets/cover.png)

# RouteLab 4

A digital logic trainer by **Abdelrahman Ahmed Saleh**. Two select bits choose one of four channels. The multiplexer reads from that channel, while the demultiplexer addresses the corresponding output.

## Follow the signal

![Four-frame animation showing the selected MUX input and DEMUX output for addresses 00 through 11](assets/routes.gif)

The highlighted line marks the selected path in each circuit. For example, at `10`, the MUX reads **D2** and the DEMUX selects **Y2**. The 74LS139 has active-low outputs, so with its enable held low, Y2 goes low and the other three outputs stay high.

| Select bits | MUX input | DEMUX output |
|:---:|:---:|:---:|
| 00 | D0 | Y0 |
| 01 | D1 | Y1 |
| 10 | D2 | Y2 |
| 11 | D3 | Y3 |

## Circuit schematic

The board uses a **74LS153** multiplexer, a **74LS139** decoder/demultiplexer and a **74LS04** inverter. [View the KiCad schematic (PDF)](schematic.pdf).
