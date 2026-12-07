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

## Python Code
```py
import numpy as np
import matplotlib.pyplot as plt

# Constants
h = 6.626e-34
c = 3e8
wavelength = 1550e-9
nu = c / wavelength

# Parameters
nsp = 1.2
B = 50e9
Pin = 1e-6

# 1. Gain vs Pump Power
pump_power = np.linspace(0.01, 0.2, 50)

G_linear = 1 + 50 * (pump_power / (pump_power + 0.05))
G_dB = 10 * np.log10(G_linear)

plt.figure()
plt.plot(pump_power, G_dB)
plt.xlabel("Pump Power (W)")
plt.ylabel("Gain (dB)")
plt.title("Gain vs Pump Power")
plt.grid()
plt.show()

# 2. EDFA Gain Spectrum
wavelength_nm = np.linspace(1525, 1565, 100)

G_spec = 30 * np.exp(-((wavelength_nm - 1535) / 10)**2)

plt.figure()
plt.plot(wavelength_nm, G_spec)
plt.xlabel("Wavelength (nm)")
plt.ylabel("Gain (dB)")
plt.title("EDFA Gain Spectrum")
plt.grid()
plt.show()

# 3. Noise Figure
F = 2 * nsp * (G_linear - 1) / G_linear
NF_dB = 10 * np.log10(F)

plt.figure()
plt.plot(G_dB, NF_dB)
plt.xlabel("Gain (dB)")
plt.ylabel("Noise Figure (dB)")
plt.title("Noise Figure vs Gain")
plt.grid()
plt.show()

# 4. ASE Power
P_ASE = 2 * nsp * (G_linear[-1] - 1) * h * nu * B

print("Maximum Gain =", round(G_dB[-1], 2), "dB")
print("Noise Figure =", round(NF_dB[-1], 2), "dB")
print("ASE Power =", "{:.3e}".format(P_ASE), "W")

```											
## Output

<img width="427" height="570" alt="image" src="https://github.com/user-attachments/assets/402b6015-1150-4933-9cd1-e2b10e714bab" />

<img width="537" height="332" alt="image" src="https://github.com/user-attachments/assets/4f12b817-0697-4732-ab63-0caa945b14a1" />

## Result

EDFA provides ~20–24 dB gain with ~5 dB noise figure.
