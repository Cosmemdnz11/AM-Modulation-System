# AM-Modulation-System
Este proyecto implementa un sistema de modulación AM en Python para analizar el impacto del ruido blanco en la transmisión de señales.
import numpy as np
import matplotlib.pyplot as plt

# 1. Parámetros de la simulación
fs = 10000          # Frecuencia de muestreo
t = np.arange(0, 0.05, 1/fs) 

fm = 100            # Frecuencia mensaje
fc = 1000           # Frecuencia portadora
Ac = 1.0            # Amplitud portadora
ka = 0.8            # Índice de modulación

# 2. Generación de señales
mensaje = np.cos(2 * np.pi * fm * t)
portadora = Ac * np.cos(2 * np.pi * fc * t)
# Ecuación de Modulación AM estándar
señal_modulada = (Ac + ka * mensaje) * np.cos(2 * np.pi * fc * t)

# 3. Ruido
ruido = np.random.normal(0, 0.2, len(t))
señal_con_ruido = señal_modulada + ruido

# 4. Creación de las gráficas
fig, ax = plt.subplots(3, 1, figsize=(10, 10))

ax[0].plot(t, mensaje, color='blue')
ax[0].set_title("Señal del Mensaje (Información)")
ax[0].grid(True)

ax[1].plot(t, señal_modulada, color='green')
ax[1].set_title("Señal Modulada (AM)")
ax[1].grid(True)

ax[2].plot(t, señal_con_ruido, color='red')
ax[2].set_title("Señal con Ruido (Simulación de Canal)")
ax[2].grid(True)

plt.tight_layout()
plt.show()
