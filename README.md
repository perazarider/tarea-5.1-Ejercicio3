

import numpy as np
import matplotlib.pyplot as plt


x_points = np.array([2.0, 4.0, 6.0, 8.0])   # altitud (km)
y_points = np.array([2500, 2300, 2150, 2050]) # consumo (kg/h)


def lagrange_interpolation(x, x_points, y_points):
    n = len(x_points)
    result = 0
    for i in range(n):
        term = y_points[i]
        for j in range(n):
            if i != j:
                term *= (x - x_points[j]) / (x_points[i] - x_points[j])
        result += term
    return result

x_eval = 5.0
y_eval = lagrange_interpolation(x_eval, x_points, y_points)

print(f"Consumo estimado a {x_eval} km: {y_eval:.2f} kg/h")

x_values = np.linspace(min(x_points), max(x_points), 200)
y_values = [lagrange_interpolation(x, x_points, y_points) for x in x_values]


plt.figure(figsize=(8,5))
plt.plot(x_values, y_values, label="Polinomio de Lagrange", color="blue")
plt.scatter(x_points, y_points, color="red", label="Datos originales")
plt.scatter(x_eval, y_eval, color="green", marker="x", s=100, label=f"Interpolación en {x_eval} km")
plt.xlabel("Altitud (km)")
plt.ylabel("Consumo (kg/h)")
plt.title("Interpolación de Lagrange - Consumo de combustible en el avión")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.savefig("consumo_avion_lagrange.png")
plt.show()
