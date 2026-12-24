# 2.4 GHz patch antenna

Design notes for a rectangular microstrip patch antenna at 2.4GHz on 1.6mm FR4.

## Dimensions

| Parameter | Value |
| --- | --- |
| Design frequency | 2.4GHz |
| Substrate | FR4, εr ≈ 4.5, 1.6mm thick |
| Patch width, W | 37.7mm |
| Patch length, L | 29.1mm |
| Minimum board and ground plane | about 57 × 49mm |
| Feed position along the length | about 9–11mm in from a radiating edge |
| Feed position across the width | centred |

## Components

- **Patch:** copper plate
- **Dielectric Substrate:** FR4
- **Ground plane:** makes the antenna radiate mostly from the patch side.
- **Feed:** a pin - 50Ω.

![Side view showing the feed pin and fringing fields](images/side-view.svg)

## Design calculations

`c` is the speed of light
`f`  frequency,
`h`  substrate thickness
`εr` relative permittivity

### 1. Width

Width mainly controls radiation efficiency, bandwidth and input resistance.

```math
W = \frac{c}{2f}\sqrt{\frac{2}{\varepsilon_r + 1}} = 37.7\ \text{mm}
```

### 2. Effective permittivity

Some of the field travels in air, so the wave sees a value slightly below that of the board.

```math
\varepsilon_{eff} = \frac{\varepsilon_r + 1}{2} + \frac{\varepsilon_r - 1}{2}\left(1 + \frac{12h}{W}\right)^{-1/2} = 4.17
```

### 3. Fringing extension

The field bulges past each end of the copper, so the patch acts longer than it is.

```math
\Delta L = 0.412h\,\frac{(\varepsilon_{eff} + 0.3)(W/h + 0.264)}{(\varepsilon_{eff} - 0.258)(W/h + 0.8)} = 0.74\ \text{mm}
```

![Fringing fields making 29.1mm of copper act like 30.6mm](images/fringing.svg)

### 4. Length

Length sets the resonant frequency. The fringing extension is subtracted at both ends.

```math
L = \frac{c}{2f\sqrt{\varepsilon_{eff}}} - 2\Delta L = 30.9 - 1.48 = 29.1\ \text{mm}
```

Without this correction, the patch would resonate near 2.29GHz.

## Feed position

Impedance is highest at the radiating edges and close to zero at the centre, so the feed sits between them:

```math
R(y) \approx R_{edge}\cos^2\left(\frac{\pi y}{L}\right)
```

Here `y` is the distance in from a radiating edge. `R_edge` is roughly 150–300 Ω, depending on losses. Centring the feed across the width avoids exciting a second, unwanted resonance.

## Substrate options

Patch sizes at 2.4GHz with a 1.6mm thickness:

| Material | εr | W × L | Trade-off |
| --- | --- | --- | --- |
| FR4 | 4.4 | 38 × 29mm | Cheap, lossy |
| RO4003C | 3.55 | 41 × 33mm | Low loss, costs more |
| Air | 1.0 | 62 × 60mm | Efficient, largest |

## Limitations

- FR4 permittivity varies between batches, which shifts the frequency.
- On FR4, a 1 mm change in length moves the resonance by about 80MHz.
- A single patch on 1.6 mm FR4 may not cover the full 2400–2483.5 MHz Wi-Fi band.
