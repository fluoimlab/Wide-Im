[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner-direct-team.svg)](https://stand-with-ukraine.pp.ua)

Upright widefield fluorescence imaging
==============================

_Fluorescence Imaging Laboratory, Kyiv, Ukraine_

> [!IMPORTANT]
>
> Imaging setup is currently under development

<p align="center">
<img src="pic/frame_3.jpeg" width="500"></a>
</p>



__Leica DM RXA2 frame__

###  Overview

| Parameter                   | Value                                                        |
| --------------------------- | ------------------------------------------------------------ |
| Objectives                  | 10X 0.4 (dry), 20X 0.7 (water/gly./oil), 40X 1.25 (oil), 63X 1.4 (oil) |
| Excitation wavelengths      | 405 nm, 488 nm, 540 nm                                       |
| Leica emission filter cubes | A (UV/Blue), I3 (Blue/Green), N2.1 (Green/Red)               |
| Monochrome camera           | Basler Ace 2R Pro (16.1 Mpx)                                 |

# Dateailed parameters
## Objectives
| Designation | Mag. | NA | px size (bin 1) | Immersion | Working distance | Coverglass | P/N |
|---|---|---|---|---|---|---|---|
| HC PL APO 10x/0.40 CS ∞/0.17/A | 10X | 0.40 | 0.274 μm/px | Dry | 2.20 mm | 0,17 mm | 11506511 |
| HC PL APO 20x/0.70 IMM CORR (CS, λ blue) | 20X | 0.70 | 0.137 μm/px | Water, glycerol, oil | 0.26 mm | Universal | 11506191 |
| HCX PL APO 40x/1.25-0.75 OIL CS ∞/0.17/E | 40X | 1.25–0.75 | 0.069 μm/px | Oil | 0.10 mm | 0,17 мм | 11506179 |
| HCX PL APO 63x/1.40-0.60 OIL ∞/0.17/E (CS, λ blue) | 63X | 1.40–0.60 | 0.044 μm/px | Oil | 0.10 mm | 0,17 mm | 11506192 |

## Illumination

> [!IMPORTANT]
>
> The spectra are approximate, based on available spectra for similar models (Lumencore Aura II/Spectra III)

|Ch. name| Installed filters mid **λ** | Typical dyes |
|:-:|:-:|:-:|
|Violet/DAPI|390 nm|DAPI, Hoechst, BFP|
|Cyan/GFP  |475 nm|FITC, GFP, Alexa 488|
|Green/Cy3 |542 nm|TRITC, RFP, Alexa 555|
|Red/Cy5   |632 nm|Alexa 633|

<p align="center">
<img src="pic/m_spec_lynx.png" width="700"></a>
</p>

__Lumencor Lynx ligth engine spectral output__

## Detection

> [!WARNING]
>
> Currently, there is no set of filters suitable for the red excitation channel (Leica __Y5__ or __CY5__ filter cubes) and cube A is not optimal for Lynx viloet line.
> 

| Cube | Excitation range | Excitation filter | Dichroic mirror | Emission filter | P/N | Typical dyes |
|---|---|---|---|---|---|---|
| A | UV | BP 340–380 (≈360/40) | 400 | LP 425 | 11513873 | DAPI, Hoechst |
| I3 | blue | BP 450–490 (≈470/40) | 510 | LP 515 | 11513878 | FITC, GFP, Alexa 488 |
| N2.1 | green | BP 515–560 (≈540/45) | 580 | LP 590 | 11513882 | Cy3, TRITC |

| Cube |                           Spectra                            |
| :--: | :-----------------------------------------: |
|  A   | <img src="pic/spec_a.png" width="700"> |
|  I3  | <img src="pic/spec_i3.png" width="700"> |
| N2.1 | <img src="pic/spec_n21.png" width="700"> |

# Design notes

## Camera
| Model           | Basler Ace 2R Pro    |
| --------------- | -------------------- |
| ID              | a2A5320-23umPRO      |
| Sensor          | Sony IMX542 (CMOS)   |
| Sensor size     | 14.58x8.31 mm (1.1") |
| Sensor diagonal | 16.78 mm             |
| Pixels (HxV)    | 5320x3032 (16.1 Mpx) |
| Pixel size      | 2.74x2.74 μm         |
| Bit depth       | 8 bit/12 bit         |
| Frame rate      | up to 24 fps         |

### GPIO configuration
Pylon Viewer v26.* camera parameters, category __Digital I/O Control__:

- __Line Selector:__ Line 2
- __Line Inverter:__ not selected
- __Line Mode:__ Output
- __Line Source:__ Exposure Active

__Basler Ace 2R Pro GPIO pinout__
<p align="center">
<img src="pic/GPIO_Ace2R.png" width="500"></a>
</p>


## Light engine
Lumencor Lynx (__Lynx 4-GEH-FA__, serial No. 7918, power supply 24V / 1.7A DC) - 4 colour OEM modification of the Lumencor Aura II/Spectra.

### Light path
<img src="pic/Lynx_light_path.jpg" style="zoom:20%;" />

__Top filter__ - 390-475-632 (11-1083)
__Bottom filter__ - 542/33-25
__Dichroic mirror__ - unidentified

### Wavelength
> [!NOTE]
>
> It's estimated channels wavelength, exact filters parameters are unknown.

|Ch. name| Installed filters mid **λ** | Lynx DB15 IN | Approx. power at the Olympus U-LLG150 output |
|:-:|:-:|:-:|:-:|
|Violet (405 nm)|390 nm|3|24 mW|
|Cyan (488 nm)  |475 nm|12|23 mW|
|Green (540 nm) |542 nm|2|12 mW|
|Red (640 nm)   |632 nm|1|14 mW|

### TTL trigger IN
> [!NOTE]
>
> Lynx's DB15M pin-out is the same with Lumencor Aura II and with standart VGA distlay cables.

<img src="pic/Aura_DB-15_trigger_IN.png" style="zoom:70%;" />

## Sync
Sync with [Arduino](https://micro-manager.org/Arduino).

- Bauderate: 57600
- Responce timeout: 2000 ms
- Trigger: Arduino pin 2 -> camera GPIO pin 4 or _auto shutter on_

### ArduMM digital IO

| Arduino Pin | Bit  | Arduino Switch State | Lynx Pin | Colour |
| :--- | :--- | :--------------- | ---- | :--- |
|  8   |  0   |        1         | 3 | Violet |
|  9   |  1   |        2         | 12 | Cyan |
|  10  |  2   |        4         | 2 | Green |
|  11  |  3   |        8         | 1  | Red |

## Micromanager configuration
All control is provided with [Micro-Manager](https://micro-manager.org/) and [pymmcore-plus](https://pymmcore-plus.github.io/pymmcore-plus/) library with [pymmcore-gui](https://github.com/pymmcore-plus/pymmcore-gui) GUI.

__Configuration__
| Component    | Desctiption            | Vesrsion/link                           | Port    | Note                                 |
| ------------ | ---------------------- | ------------------------------------------------------------ | ------- | ------------------------------------ |
| MM Core | MicroManager 2.0 | ≥2026.* | - |  |
| Frame        | Leica DMI series        | [Leica DMI](https://micro-manager.org/LeicaDMI)                                                           | USB to Seiral adapter (RS232 to USB) |                                      |
| Camera       | Custom updated Basler device adapter | BaslerPylonModern | USB 3.0 | Pylon version >26.0, device adapter avaliable in `hardware/firmware/basler` |
| Ligth engine | Laser control wtih TTL | [Arduino](https://micro-manager.org/Arduino)                 | USB 2.0 (virtual COM) | Change ArduMM version in sketch to 2, sketch avaliable in `hardware/firmware/arduino` |
# License 
This open-source project is released under the CERN Open Hardware License. Our aims are to promote open scientific hardware development and to share our engineering solutions.