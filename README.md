# Semielipsoide Eutímico

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25658989.svg)](https://doi.org/10.5281/zenodo.25658989)

Simulador interactivo 3D/2D y formalización geométrica del **Modelo del Semielipsoide Eutímico**, una propuesta para representar la regulación emocional de forma personalizada y temporal.

| Recurso | Enlace |
|---|---|
| Simulador interactivo | [Abrir en 3D / 2D](https://antonioda2004.github.io/semielipsoide-eutimico/) |
| Paper oficial | [Ver publicación en Zenodo](https://doi.org/10.5281/zenodo.25658989) |

---

## Descripción del modelo

El modelo representa el estado afectivo y la estabilidad emocional mediante una desigualdad cuadrática tridimensional. Las tres dimensiones comparten la capacidad de regulación definida por el semielipsoide:

```text
t²/a² + e²/b² + (Δτ)²/c² ≤ 1
```

| Variable | Significado | Interpretación |
|---|---|---|
| t | Tranquilidad | t > 0: calma o relajación; t < 0: nerviosismo o activación tensa |
| e | Estado emocional / valencia | e > 0: bienestar o felicidad; e < 0: tristeza o malestar |
| Δτ | Duración | Tiempo consecutivo que se mantiene el desvío afectivo; Δτ ≥ 0 |

Los semiejes (a, b, c) son los márgenes máximos individuales de tolerancia. Se calibran en una escala de 0 a 10, con anclas cualitativas equidistantes:

**0 · 2.5 · 5 · 7.5 · 10**

## Métricas principales

| Métrica | Definición |
|---|---|
| Índice de carga eutímica, I | Evalúa si el episodio está dentro de eutimia (I ≤ 1.0), en el borde (0.85 ≤ I ≤ 1.0) o fuera de equilibrio (I > 1.0) |
| Capacidad total de regulación, C_total | Suma directa de los semiejes: C_total = a + b + c, con C_total dentro de [0, 30] |
| Espectro afectivo probabilístico | Distribución dinámica que suma 100% entre cinco estados: **Depresión, Subdepresión, Eutimia, Hipomanía y Manía**, según I y el signo de e |

## Contenido del repositorio

- [`index.html`](index.html) — Simulador web interactivo con renderizado 3D mediante Three.js y corte transversal 2D en tiempo real.
- Documento PDF del artículo técnico, disponible también en Zenodo.

## Autor

**Antonio De Angelis** · ORCID: [0009-0004-5003-4265](https://orcid.org/0009-0004-5003-4265)

## Cómo citar

> De Angelis, A. (2026). *El Modelo del Semielipsoide Eutímico: Una formalización geométrica personalizada y temporal de la regulación emocional*. Zenodo. https://doi.org/10.5281/zenodo.25641529

## Licencia

* **Código del simulador:** Licencia MIT.
* **Documento científico:** Creative Commons Attribution 4.0 International (CC BY 4.0).
