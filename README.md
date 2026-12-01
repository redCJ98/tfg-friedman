# Integración numérica de las ecuaciones de Friedmann

**Trabajo Fin de Grado en Física · Universidad de Córdoba, Facultad de Ciencias**
Autor: Carlos Juan Blanco · Código del TFG: FS19-4-FSC · Julio de 2020

📄 **[Leer la memoria completa (PDF)](docs/TFG_Integracion_numerica_ecuaciones_Friedmann.pdf)**

![Evolución del factor de escala para distintos tipos de universo](images/comparacion_universos.png)

*Evolución del factor de escala a(t) de un universo de materia, de radiación, de energía oscura y del modelo ΛCDM. El origen de tiempos es el presente (a = 1).*

## Resumen

En este trabajo se resuelve numéricamente la primera ecuación de Friedmann con Python (`scipy.integrate.odeint`), tras adimensionalizarla con la constante de Hubble. Primero se valida el código con los universos que tienen solución analítica (materia, radiación y energía oscura) y después se resuelve el modelo ΛCDM, que combina materia, radiación y energía oscura y no tiene solución analítica.

Con los parámetros de Planck 2018 (H₀ = 67,4 km/s/Mpc, Ωₘ = 0,3111, Ω_R = 5,041·10⁻⁵) el universo ΛCDM pasa de una expansión decelerada a una acelerada hace unos 7 000 millones de años y tiene una edad de aproximadamente **13,8 Gyr**.

### Edades obtenidas (universos planos)

| Universo | Edad |
|---|---|
| Solo materia | 9,673 Gyr |
| Solo radiación | 7,255 Gyr |
| Solo energía oscura (w = −1) | infinita |
| Materia + energía oscura | 13,843 Gyr |
| ΛCDM | ≈ 13,8 Gyr |

## Contenido del repositorio

```
├── docs/
│   └── TFG_Integracion_numerica_ecuaciones_Friedmann.pdf   # memoria completa
├── notebooks/
│   ├── 01_primer_intento_friedmann.ipynb    # primera aproximación, sin adimensionalizar
│   └── 02_friedmann_adimensional.ipynb      # ecuación adimensional: resultados de la memoria
├── images/
├── requirements.txt
└── README.md
```

- **`02_friedmann_adimensional.ipynb`** contiene el código que genera los resultados de la memoria: universos de materia (con curvatura), radiación, energía oscura, materia + energía oscura y ΛCDM, con comparación frente a las soluciones analíticas.
- **`01_primer_intento_friedmann.ipynb`** es el punto de partida del trabajo, con la ecuación sin adimensionalizar y unidades arbitrarias. Se conserva por su valor histórico.

## Cómo ejecutarlo

### Opción 1: en el navegador, sin instalar nada
[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TU_USUARIO/TU_REPOSITORIO/blob/main/notebooks/02_friedmann_adimensional.ipynb)

### Opción 2: en local
```bash
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
cd TU_REPOSITORIO
python -m pip install -r requirements.txt
jupyter notebook
```
Después abre cualquiera de los cuadernos de la carpeta `notebooks/`.

## Referencias principales

- Planck Collaboration (2018). *Planck 2018 results. VI. Cosmological parameters.* arXiv:1807.06209
- Dodelson, S. & Schmidt, F. (2020). *Modern Cosmology.* Academic Press.
- Bibliografía completa en la memoria.

## Licencia

El código se distribuye bajo licencia MIT (ver `LICENSE`). La memoria en PDF es © Carlos Juan Blanco, 2020.

---

### English summary

Final Degree Project (Physics, University of Córdoba, 2020). The first Friedmann equation is made dimensionless and integrated numerically with SciPy’s `odeint` for matter-, radiation- and dark-energy-dominated universes (checked against their analytical solutions) and for the ΛCDM model. With Planck 2018 parameters the ΛCDM universe is 13.8 Gyr old and switches from decelerated to accelerated expansion roughly 7 Gyr ago. The thesis is written in Spanish; the code is in `notebooks/`.
