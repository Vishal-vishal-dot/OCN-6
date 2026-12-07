# Optical Amplifier (EDFA) Performance Analysis

## Aim: 
To study the gain and noise performance of an Erbium Doped Fiber Amplifier (EDFA) using Python simulation.

## Apparatus/Software Required:
	Python (NumPy) in Google Colab

## Theory:
	EDFA amplifies optical signals in the C band (1530–1565 nm) using stimulated emission.
	Gain depends on wavelength and pump power.
	Noise figure quantifies SNR degradation.

## Formulas:
## Key Equations
## 1. Gain
Amplifier gain:
G=P_out/P_in 

Gain in dB:
G_dB=10〖log⁡〗_10 (P_out/P_in )

________________________________________
## 2. ASE Power
P_ASE=2n_sp (G-1)hνB_o

where:
	n_sp= spontaneous emission factor 
	G= amplifier gain (linear) 
	h= Planck's constant 
	ν= optical frequency 
	B_o= optical bandwidth 
________________________________________
## 3. Noise Figure
Noise Factor:
F=(SNR_in)/(SNR_out )

For EDFA:
F=2n_sp  (G-1)/G

Noise Figure in dB:
NF=10〖log⁡〗_10 (F)

For high-gain EDFAs (G≫1):
NF≈10〖log⁡〗_10 (2n_sp)

Typical commercial EDFAs have:
NF≈4"-" 6" dB"

________________________________________
## Typical Practical Values
Parameter	Typical Value
Pump wavelength	980 nm / 1480 nm
Signal wavelength	1530–1565 nm
Peak gain	25–40 dB
Saturation output power	10–23 dBm
Noise figure	4–6 dB
Fiber length	5–20 m

## Sample Output
   	Graph: Gain spectrum curve peaking near 1550 nm.
<img width="528" height="388" alt="image" src="https://github.com/user-attachments/assets/15e6aaff-d3f3-42d1-aa76-66bb575b6c93" />
<img width="518" height="469" alt="image" src="https://github.com/user-attachments/assets/cce70c57-34f5-4634-a90e-df47c4e45b62" />
<img width="561" height="461" alt="image" src="https://github.com/user-attachments/assets/0f298da2-0dc1-43fd-bab6-0641a5210748" />

## Python Code
```
import numpy as np
import matplotlib.pyplot as plt
h, c = 6.626e-34, 3e8
freq = c / 1550e-9
nsp, bw, p_in = 1.2, 50e9, 1e-6
pump = np.linspace(0.01, 0.2, 50)
lin_gain = 1 + 45 * pump / (pump + 0.04)
db_gain = 10 * np.log10(lin_gain)
wl = np.linspace(1530, 1565, 100)
gain_wl = 30 * np.exp(-0.5 * ((wl - 1545) / 9) ** 2)
nf = 10 * np.log10(1 / lin_gain + 2 * nsp * (1 - 1 / lin_gain))
ase = 2 * nsp * (lin_gain - 1) * h * freq * bw
plots = [
    (pump, db_gain, "Pump Power (W)", "Gain (dB)", "EDFA Gain vs Pump Power"),
    (wl, gain_wl, "Signal Wavelength (nm)", "Gain (dB)", "EDFA Gain Spectrum"),
    (db_gain, nf, "Gain (dB)", "Noise Figure (dB)", "Noise Figure vs Gain"),
]
for x, y, xl, yl, t in plots:
    plt.figure(figsize=(7, 4))
    plt.plot(x, y, linewidth=2)
    plt.xlabel(xl)
    plt.ylabel(yl)
    plt.title(t)
    plt.grid()
    plt.show()
print("EDFA Performance Analysis")
print(f"Input Power     : {p_in:.2e} W")
print(f"Output Power    : {lin_gain[-1] * p_in:.2e} W")
print(f"Maximum Gain    : {db_gain[-1]:.2f} dB")
print(f"Noise Figure    : {nf[-1]:.2f} dB")
print(f"ASE Noise Power : {ase[-1]:.2e} W")
```

## Output
<img width="899" height="930" alt="image" src="https://github.com/user-attachments/assets/4c9b9698-d3a3-40da-a6f9-c2d4b48b2336" />

<img width="609" height="393" alt="image" src="https://github.com/user-attachments/assets/961dd742-65af-4305-8f09-0dad1a44b9ea" />
<img width="609" height="393" alt="image" src="https://github.com/user-attachments/assets/132f9337-5ef8-46f8-b04d-564606789bc2" />
<img width="631" height="393" alt="image" src="https://github.com/user-attachments/assets/c86594a8-22af-46fc-87fd-9ecfe1c1438e" />
<img width="301" height="128" alt="image" src="https://github.com/user-attachments/assets/63dcb7b1-a4b0-4fd0-85af-ddbda49c05ec" />



## Result
The EDFA was simulated in Python, showing gain rising with pump power to about 15.9 dB, a gain spectrum peaking in the C band, and a low noise figure of about 3.7 dB at high gain.
