# Semielipsoide Eutímico

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25656918.svg)](https://doi.org/10.5281/zenodo.25656918)

Simulador interactivo 3D/2D y formalización geométrica del **Modelo del Semielipsoide Eutímico** (regulación emocional personalizada y temporal).

* **Simulador interactivo (3D / 2D):** https://antonioda2004.github.io/semielipsoide-eutimico/
* **Paper oficial (Zenodo DOI):** https://doi.org/10.5281/zenodo.25641529

---

## Descripción del modelo

El modelo representa el estado afectivo y la estabilidad emocional mediante una desigualdad cuadrática tridimensional que asume una **capacidad de regulación compartida** entre sus dimensiones:

$$\frac{t^2}{a^2} + \frac{e^2}{b^2} + \frac{(\Delta\tau)^2}{c^2} \le 1$$

* **$t$ (Tranquilidad):** $t > 0$ calma o relajación; $t < 0$ nerviosismo o activación tensa.
* **$e$ (Estado emocional / valencia):** $e > 0$ bienestar o felicidad; $e < 0$ tristeza o malestar.
* **$\Delta\tau \ge 0$ (Duración):** tiempo consecutivo que se mantiene el desvío afectivo (al ser no negativa, la región forma un *semielipsoide*).

Los semiejes $(a, b, c)$ son los márgenes máximos individuales de tolerancia, calibrados en una escala de $0$ a $10$ con anclas cualitativas equidistantes ($0, 2.5, 5, 7.5, 10$).

## Métricas principales

* **Índice de carga eutímica ($I$):** evalúa si el episodio se encuentra dentro de eutimia ($I \le 1.0$), en el borde ($0.85 \le I \le 1.0$) o fuera de equilibrio ($I > 1.0$).
* **Capacidad total de regulación ($C_{\text{total}}$):** suma directa de los semiejes calibrados ($a + b + c \in [0, 30]$).
* **Espectro afectivo probabilístico:** distribución dinámica que suma $100\%$ a lo largo de cinco estados (*Depresión, Subdepresión, Eutimia, Hipomanía y Manía*) según $I$ y el signo de $e$.

## Contenido del repositorio

* `index.html` — Simulador web interactivo (renderizado 3D con Three.js y corte transversal 2D en tiempo real).
* Documento PDF del artículo técnico (también disponible permanentemente en Zenodo).

## Autor

**Antonio De Angelis** · ORCID: [0009-0004-5003-4265](https://orcid.org/0009-0004-5003-4265)

## Cómo citar

> De Angelis, A. (2026). *El Modelo del Semielipsoide Eutímico: Una formalización geométrica personalizada y temporal de la regulación emocional*. Zenodo. https://doi.org/10.5281/zenodo.25641529

## Licencia

* **Código del simulador:** Licencia MIT.
* **Documento científico:** Creative Commons Attribution 4.0 International (CC BY 4.0).
