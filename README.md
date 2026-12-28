<div align="center">

# DevRuler

**A custom PCB ruler for developers to show off their identity without saying a word.**

A ruler made out of a circuit board, with hardware footprints, everyday commands and SI unit conversions printed right on it.

![Hackatime](https://hackatime.hackclub.com/api/v1/badge/U0B4TE3MN1G/Senvor/DevRuler)

**[Website](https://senvor.dev/projects/devruler/)**

<a href="https://senvor.dev/projects/devruler/"><img src="assets/render-front.png" alt="DevRuler 3D render, front" width="800" /></a>
<img src="assets/render-back.png" alt="DevRuler 3D render, back" width="800" />

</div>

---

## What is it?

It's an everyday ruler for developers, made out of a real circuit board. It has no electronics on it. The whole design is printed on the board itself, so the PCB is the ruler.

I packed it with stuff that's handy when you're at your desk building things: hardware footprints, commands and unit conversions.

## Why I Built It

I have always loved watching hardware videos on YouTube, and one day I found a video showcasing a PCB ruler. I was instantly obsessed with the idea and decided to make my own custom PCB ruler.

I looked for a good Hack Club program to make it in, found Forge, a hardware-only Hack Club program, and started working on it there.

## Features

- **Hardware footprints** for quick sizing. Honestly, I just picked a random mix of them.
- **Everyday commands** for the moments when your brain completely blanks on basic commands.
- **Basic SI unit conversions** so you never have to Google them again.
- **Sweet branding** from [Hack Club](https://hackclub.com/) and their awesome hardware program, [Forge](https://forge.hackclub.com/)!

<div align="center">
  <img src="assets/PCB.png" alt="PCB design in KiCad" width="700" />
  <br/>
  <i>The raw KiCad layout. I designed the whole board from scratch.</i>
</div>

<div align="center">
  <img width="800" alt="JLCPCB quote" src="https://github.com/user-attachments/assets/8a448917-cd71-45b3-ac50-17768dd789c3" />
  <br/>
  <i>The manufacturing quote and preview from JLCPCB.</i>
</div>

It arrived! The boards showed up from JLCPCB and they look great.

| Front | Back |
|:---:|:---:|
| <img src="assets/final-front.jpg" alt="Front of DevRuler" width="350" /> | <img src="assets/final-back.jpg" alt="Back of DevRuler" width="350" /> |

## Bill of Materials

Also in [BOM.csv](BOM.csv).

| Item | Qty | Supplier | Cost/item | Total Cost | Link |
|---|---:|---|---:|---:|---|
| DevRuler PCB | 5 | jlcpcb | $5.664 | $28.32 | https://jlcpcb.com/ |
| Estimated total shipping | 1 | jlcpcb | | $9.92 | |

There's nothing to solder and nothing to flash. The board is the whole thing.

## Getting Started

### Getting the files

```
git clone https://github.com/Senvor/DevRuler.git
cd DevRuler
```

- To open or edit the design, you need [KiCad](https://www.kicad.org/) 10. Open `pcb/DevRuler.kicad_pro`.
- The ready-to-order Gerbers and drill files are in `output files/DevRuler.zip`.

### Fabrication (JLCPCB)

1. Go to [JLCPCB](https://jlcpcb.com/) and upload `output files/DevRuler.zip`.
2. Check the board preview, then pick your quantity (I ordered 5).
3. Place the order and wait for your rulers to show up.

## Help

- KiCad won't open the project? It was made in KiCad 10, so older versions may not read it. Update KiCad.
- Changed the design? Export new Gerbers and drill files from KiCad and zip them before uploading, the old zip won't have your changes.
- JLCPCB preview looks wrong? Check the board outline (Edge.Cuts) before ordering.

## Tech Stack

- **KiCad** - schematic and PCB design
- **JLCPCB** - PCB fabrication

## Project Structure

```
DevRuler/
├── pcb/
│   ├── DevRuler.kicad_pro   # KiCad project
│   ├── DevRuler.kicad_sch   # schematic
│   └── DevRuler.kicad_pcb   # the board layout
├── output files/
│   └── DevRuler.zip         # Gerbers and drill files for JLCPCB
├── assets/                  # README images
├── BOM.csv                  # bill of materials
├── journal.md               # build journal
└── LICENSE
```

## Build Journal

Every session, with timelapses and screenshots, is in [journal.md](journal.md).

## What I Learned

- Designing a PCB from scratch in KiCad
- Using silkscreen for text, scales and graphics, so the board itself is the design
- Getting a board ready for JLCPCB: Gerbers, the board outline, and checking everything before ordering
- Taking a project through a Hack Club program, from an idea to a board in my hand

## License

This project is licensed under the [MIT License](LICENSE). You're free to use, modify, and share it, as long as the original copyright notice is kept.
