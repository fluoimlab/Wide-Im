[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner-direct-team.svg)](https://stand-with-ukraine.pp.ua)

Upright widefield fluorescence imaging
==============================

_Fluorescence Imaging Laboratory, Kyiv, Ukraine_

> [!IMPORTANT]
>
> Imaging setup is currently under development

<p align="center">
<img src="pic/frame_0.jpeg" width="500"></a>
</p>

__Leica DM RXA2 frame__

#  Overview

| Parameter                   | Value                                          |
| --------------------------- | ---------------------------------------------- |
| Objectives                  | 10X 0.4, 20X 0.7, 40X 1.25, 63X 1.4            |
| Excitation wavelengths      | 405 nm, 488 nm, 540 nm                         |
| Leica emission filter cubes | A (UV/Blue), I3 (Blue/Green), N2.1 (Green/Red) |
| Monochrome camera           | PointGrey Grasshopper 3 (GS3-U3-23S6M-C)       |

# Dateailed parameters
## Objectives
| Designation | Mag. | NA | Immersion | Working distance | Coverglass | DIC-prism | ID |
|---|---|---|---|---|---|---|---|
| HC PL APO 10x/0.40 CS ∞/0.17/A | 10X | 0.40 | Dry | 2.20 mm | 0,17 mm | A | 11506511 |
| HC PL APO 20x/0.70 IMM CORR (CS, λ blue) | 20X | 0.70 | Water, glycerol, oil | 0.26 mm | Universal | C | 11506191 |
| HCX PL APO 40x/1.25-0.75 OIL CS ∞/0.17/E | 40X | 1.25–0.75 | Oil | 0.10 mm | 0,17 мм | E | 11506179 |
| HCX PL APO 63x/1.40-0.60 OIL ∞/0.17/E (CS, λ blue) | 63X | 1.40–0.60 | Oil | 0.10 mm | 0,17 mm | E | 11506192 |

## Illumination

|Ch. name| Installed filters mid **λ** | Typical dyes |
|:-:|:-:|:-:|
|Violet/DAPI|390 nm|DAPI, Hoechst|
|Cyan/GFP  |475 nm|FITC, GFP, Alexa 488|
|Green/Cy3 |542 nm|TRITC, RFP/mCherry, Alexa 555|
|Red/Cy5   |632 nm|Alexa 633|

<p align="center">
<img src="pic/m_spec_lynx.png" width="700"></a>
</p>

__Lumencor Lynx ligth engine spectral output__

> [!IMPORTANT]
>
> The spectra are approximate, based on available spectra for similar models (Lumencore Aura II/Spectra III)

## Detection
| Cube | Excitation range | Excitation filter | Dichroic mirror | Emission filter | ID | Typical dyes |
|---|---|---|---|---|---|---|
| A | UV | BP 340–380 (≈360/40) | 400 | LP 425 | 11513873 | DAPI, Hoechst |
| I3 | blue | BP 450–490 (≈470/40) | 510 | LP 515 | 11513878 | FITC, GFP, Alexa 488 |
| N2.1 | green | BP 515–560 (≈540/45) | 580 | LP 590 | 11513882 | Cy3, TRITC |

| Cube |                           Spectra                            |
| :--: | :-----------------------------------------: |
|  A   | <img src="pic/spec_a.png" width="700"> |
|  I3  | <img src="pic/spec_i3.png" width="700"> |
| N2.1 | <img src="pic/spec_n21.png" width="700"> |

> [!WARNING]
>
> Currently, there is no set of filters suitable for the red excitation channel
> 
# Design notes

## Camera
| Model           | PointGrey/FLIR Grasshopper 3 |
| --------------- | ---------------------------- |
| ID              | GS3-U3-23S6M-C               |
| Sensor          | Sony IMX174 (CMOS)           |
| Sensor size     | 11.25x7.03 mm (1/1.2")       |
| Sensor diagonal | 13.4 mm                      |
| Pixels (HxV)    | 1920x1200 (2.3 Mpx)          |
| Pixel size      | 5.86x5.85 μm                 |
| Frame rate      | up to 162 fps                |

__Grasshopper 3 GPIO pinout__
<p align="center">
<img src="pic/GPIO_GS3.png" width="700"></a>
</p>

## Light engine
Lumencor Lynx (__Lynx 4-GEH-FA__, serial No. 7918, power supply 24V / 1.7A DC) - 4 colour OEM modification of the Lumencor Aura II/Spectra.

### Light path
<img src="pic/Lynx_light_path.jpg" style="zoom:50%;" />

Top filter - 390-475-632 (11-1083)
Bottom filter - 542/33-25

### Wavelength
|Ch. name| Installed filters mid **λ** | Lynx DB15 IN | Approx. power at the Olympus U-LLG150 output |
|:-:|:-:|:-:|:-:|
|Violet (405 nm)|390 nm|3|24 mW|
|Cyan (488 nm)  |475 nm|12|23 mW|
|Green (540 nm) |542 nm|2|12 mW|
|Red (640 nm)   |632 nm|1|14 mW|

> [!NOTE]
>
> It's estimated channels wavelength, exact filters parameters are unknown


### TTL trigger IN
<img src="pic/Aura_DB-15_trigger_IN.png" style="zoom:90%;" />

> [!NOTE]
>
> Lynx's DB15M pin-out is the same with Lumencor Aura II

## Sync
Sync with [Arduino](https://micro-manager.org/Arduino).

- Bauderate: 57600
- Responce timeout: 2000 ms
- Trigger: Arduino pin 2 - camera GPIO output pin 2 (white)

### ArduMM digital IO

| Pin | Bit  | Decimal Value ON | Use  | Lynx Pin |
| :--- | :--- | :--------------- | :--- | ---- |
|  8   |  0   |        1         | Violet | 3 |
|  9   |  1   |        2         | Cyan | 12 |
|  10  |  2   |        4         | Green | 2 |
|  11  |  3   |        8         | Red | 1  |

## Micromanager configuration
All control is provided with [Micro-Manager](https://micro-manager.org/) and [pymmcore-plus](https://pymmcore-plus.github.io/pymmcore-plus/) library with [napari-micromanager](https://pymmcore-plus.github.io/napari-micromanager/) GUI.

__Configuration__
| Component    | Desctiption            | Micro-manager adapter                                        | Port    | Note                                 |
| ------------ | ---------------------- | ------------------------------------------------------------ | ------- | ------------------------------------ |
| Frame        | Leica DMI series        | [Leica DMI](https://micro-manager.org/LeicaDMI)                                                           | ???     |                                      |
| Camera       | FLIR Grasshopper3 USB3 | [Point Grey Research](https://micro-manager.org/Point_Grey_Research) | USB 3.0 |                                      |
| Ligth engine | Laser control wtih TTL | [Arduino](https://micro-manager.org/Arduino)                 | ???     | Change ArduMM version in sketch to 2 |
# License 
This open-source project is released under the CERN Open Hardware License. Our aims are to promote open scientific hardware development and to share our engineering solutions.