# Material didáctico en computación cuántica (2026)

<p>
  <img src="assets/generalitat-conselleria.png" width="400" alt="Generalitat Valenciana — Conselleria de Innovación, Industria, Comercio y Turismo">
</p>

Colección de materiales docentes, trabajos académicos y artículos científicos de 2026.

El repositorio contiene **nueve documentos PDF**: dos TFM, un TFG, cuatro artículos y dos manuales. Además, incluye enlaces a **cinco prepublicaciones en arXiv** y **siete repositorios asociados al proyecto**.

## Manuales

- [Computación adiabática: un curso de introducción para matemáticos](docs/manuales/main.pdf).
- [Manual de acompañamiento: Tecnologías Cuánticas — MUCU](docs/manuales/manual.pdf).

## Trabajos académicos

- [TFM: Simulation of Regev’s Quantum Algorithm and Lattice Theory in Post-Quantum Cryptography](docs/trabajos/TFM_Alejandro_Duque.pdf).
- [TFM de Álvaro Piqueras: Quantum Risk Analysis and Transition to Post-Quantum Cryptography in Digital Certification Infrastructures](docs/trabajos/TFM_Piqueras_Alvaro.pdf).
- [TFG de Eduardo Ramos Campos: implementación y evaluación del algoritmo de Grover–Rudolph](docs/trabajos/TFG_Eduardo_GINF.pdf).

## Artículos científicos

1. Acevedo, A., y Falcó, A. (2026). Geometric complexity of quantum channels via unitary dilations. *Journal of Physics A: Mathematical and Theoretical*, **59**, 205303. [DOI: 10.1088/1751-8121/ae6add](https://doi.org/10.1088/1751-8121/ae6add). [PDF](docs/papers/Acevedo_2026_J._Phys._A%253A_Math._Theor._59_205303.pdf).

2. Mena-Durán, M. L., y Falcó Montesinos, A. (2026). Inference as the defining criterion of AI: rethinking the EU AI Act. *Law, Innovation and Technology*. Publicación online: 22 de julio de 2026. [DOI: 10.1080/17579961.2026.2705130](https://doi.org/10.1080/17579961.2026.2705130). [PDF](docs/papers/Inference%20as%20the%20defining%20criterion%20of%20AI%20%20rethinking%20the%20EU%20AI%20Act.pdf).

3. Acevedo, A., y Falcó, A. (2026). Finite-time and resolution-dependent equilibration for continuous-spectrum quantum systems. *J. Math. Phys.*, **67**, 083505. [DOI: 10.1063/5.0333547](https://doi.org/10.1063/5.0333547). [PDF](docs/papers/quantum_equilibration_v08.pdf).

4. Falcó, A., Falcó-Pomares, D., y Matthies, H. G. (2026). A rigorous and self-contained proof of the Grover-Rudolph state preparation algorithm. *AIMS Mathematics*, **11**(6), 16366–16394. [DOI: 10.3934/math.2026672](https://doi.org/10.3934/math.2026672). [PDF](docs/papers/10.3934_math.2026672.pdf).

Referencias elaboradas a partir de los PDF incluidos y los DOI facilitados.

## Prepublicaciones en arXiv

Referencias adicionales con acceso al resumen y al PDF en arXiv.

- **Experimental characterisation of compilation-dependent Grover--Rudolph probability distribution loading on a three-qubit NMR processor** — [arXiv:2611.34433](https://arxiv.org/abs/2611.34433) · [PDF](https://arxiv.org/pdf/2611.34433).
- **Arnold--Nielsen Geometry for Complexity-Deformed Noncommutative Transport** — [arXiv:2607.20388](https://arxiv.org/abs/2607.20388) · [PDF](https://arxiv.org/pdf/2607.20388).
- **On the encoding complexity of quantum numerical integration: an angle-structure characterization** — [arXiv:2604.24289](https://arxiv.org/abs/2604.24289) · [PDF](https://arxiv.org/pdf/2604.24289).
- **Density-Matrix Spectral Embeddings for Categorical Data: Operator Structure and Stability** — [arXiv:2603.01975](https://arxiv.org/abs/2603.01975) · [PDF](https://arxiv.org/pdf/2603.01975).
- **Elementary Quantum Gates from Lie Group Embeddings in U(2n): Spectral Geometry and Intrinsic Factorization Lengths** — [arXiv:2601.17936](https://arxiv.org/abs/2601.17936) · [PDF](https://arxiv.org/pdf/2601.17936).

## Repositorios asociados al proyecto

Código, datos y herramientas para reproducir los experimentos y desarrollar las aplicaciones del proyecto.

- [gr-triangulum-verification](https://github.com/afalco/gr-triangulum-verification): paquete de verificación de los experimentos de Grover–Rudolph en Triangulum. Permite comprobar la exactitud de los circuitos, reproducir análisis estadísticos y contrastar tablas con los datos depositados, sin disponer del dispositivo físico.

- [grover-rudolph-practical-implementation](https://github.com/afalco/grover-rudolph-practical-implementation): implementación del algoritmo de preparación de estados Grover–Rudolph para tres cúbits, con transpilación sin cúbits auxiliares a puertas Ry, X y CNOT. Incluye simulación, ejecución en SpinQ Triangulum y diagnóstico por etapas de los errores del hardware.

- [grover-rudolph-qae-benchmark](https://github.com/afalco/grover-rudolph-qae-benchmark): banco de pruebas de preparación de estados e integración numérica mediante estimación cuántica de amplitudes en IBM Quantum. Incluye métricas de compilación, resultados experimentales y comparaciones con Monte Carlo y cuasi-Monte Carlo.

- [qml-repo-spn](https://github.com/afalco/qml-repo-spn): código en R, datos anonimizados y resultados para reproducir un modelo inspirado en matrices de densidad aplicado a la clasificación de malignidad de nódulos pulmonares solitarios. Incluye comparaciones con modelos convencionales de aprendizaje automático y análisis de estabilidad.

- [gr-triangulum-characterisation](https://github.com/afalco/gr-triangulum-characterisation): herramientas para ejecutar y analizar la campaña de caracterización de Grover–Rudolph en el ordenador de RMN SpinQ Triangulum. Estudia siete distribuciones objetivo y compara la fidelidad, la acumulación de errores y distintas ordenaciones de los circuitos de código Gray.

- [grover-rudolph-ibm](https://github.com/afalco/grover-rudolph-ibm): código y datos asociados al TFG de Eduardo Ramos Campos, con una extensión al estudio del escalado de Grover–Rudolph en IBM Quantum. Analiza el coste del enrutado, la optimización y la fidelidad de las distribuciones preparadas al aumentar el número de cúbits.

- [spinqit-qae-triangulum](https://github.com/afalco/spinqit-qae-triangulum): implementación de integración numérica mediante estimación de amplitudes por máxima verosimilitud, con simulación y experimentos en SpinQ Triangulum e IBM Kingston. Estudia cómo la estructura de los ángulos de codificación condiciona la profundidad de los circuitos y su ejecución en hardware.

## Organización

- `docs/manuales/`: los dos manuales docentes.
- `docs/trabajos/`: los dos trabajos de fin de máster y el trabajo de fin de grado.
- `docs/papers/`: los cuatro artículos científicos.

Los PDF conservan sus nombres y contenido originales. La descripción del TFG de Eduardo Ramos Campos en este índice es temática.

## Autoría y condiciones de uso

La autoría y las condiciones de uso de cada documento son las indicadas en el propio PDF.

## Material de 2025

La colección del año anterior se mantiene en el repositorio `material-didactico-computacion-cuantica-2025`.
