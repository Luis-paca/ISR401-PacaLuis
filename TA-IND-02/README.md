# TA-IND-02 (SGA: TA-TAR-02) — Priorización de requisitos con MoSCoW, Kano y votación ponderada

> **DECLARACIÓN DE CUSTODIA Y MODALIDAD DE CONSENTIMIENTO:** Según confirmación personal del estudiante, los cinco participantes del modelo Kano (`AB-01`–`AB-05`) y los tres de votación ponderada (`BA-01`–`BA-03`) autorizaron verbalmente el **uso académico de sus respuestas y su publicación anonimizada en GitHub**, sin proporcionar nombres ni firmas. Los formularios de consentimiento adjuntos **no se clasifican como consentimientos firmados**, se conservan explícitas las observaciones visuales y tipográficas de integridad (sin presentar los hashes SHA-256 distintos como prueba de autenticidad), y **no se dispone de confirmación del docente sobre la aceptación del consentimiento verbal**. Ninguna fotografía, consentimiento original ni información de `E01`/`P01` se publica en GitHub.

## 1. Identificación académica y custodia privada

- **Universidad / Carrera:** Universidad Técnica Estatal de Quevedo (UTEQ) — Facultad de Ciencias de la Computación — Ingeniería de Software.
- **Asignatura / Docente:** Ingeniería de Requerimientos (`ISR-401`, 4.º nivel paralelo B, 2026–2027 SPA) — Ing. Gleiston Cicerón Guerrero Ulloa, PhD.
- **Estudiante / Modalidad:** Luis Alberto Paca Pilataza (`lpacap@uteq.edu.ec`) — Individual.
- **Dominio N.º 20:** Tienda de abarrotes: fiado, proveedores y caja.
- **Repositorio oficial:** https://github.com/Luis-paca/ISR401-PacaLuis (rama `main`, carpeta `TA-IND-02/`).
- **Custodia privada declarada (Google Drive institucional con acceso general restringido):** https://drive.google.com/drive/folders/1lvmYfGjnwEYbHDu_gp1N-0viU2Y8OBXd?usp=sharing *(enlace, carga y acceso restringido declarados por el estudiante; no verificados directamente desde el entorno de asistencia).*

## 2. Resumen de resultados integrados (sin alterar datos verificados)

- **Especificación (`datos/requisitos.csv`):** 20 requisitos (12 funcionales `RF-01`–`RF-12` y 8 de calidad cuantificados `RC-01`–`RC-08`), 2 actores y 10 reglas de negocio (`RN-01`–`RN-10`).
- **MoSCoW (`datos/moscow.csv`):** 13 *Must* (`83 h`), 5 *Should* (`37 h`), 1 *Could* (`8 h`), 1 *Won't* (`16 h`), Total `144 h`. Tres escenarios del porcentaje *Must*: **`57,64 %`** sobre catálogo completo (`83/144 ≤ 60 %` bajo esta interpretación), **`64,84 %`** excluyendo *Won't* (`83/128`), y **`81,37 %`** sobre Alternativa C (`83/102`).
- **Modelo Kano (`datos/kano_respuestas.csv`, `datos/kano_resultados.csv`):** 5 participantes (`AB-01`–`AB-05`, 40 pares / 80 respuestas, `0 R`, `0 Q`). Criterio metodológico adoptado `M > O > A > I` con empates `2O/2A` (`+1M`) declarados explícitamente en `C01 (RF-02)` y `C02 (RF-03)`; los 12 requisitos no evaluados constan como `No evaluado`.
- **Votación ponderada (`datos/votacion_respuestas.csv`, `datos/votacion_resultados.csv`):** 3 participantes (`BA-01`–`BA-03`, 60 puntajes, `100 + 100 + 100 = 300 pts`).
- **Correlación de Spearman (`datos/spearman.csv`):** Pearson sobre rangos medios ($n = 20$) verificado en Python/SciPy: $\rho = 0{,}24670820404143418$, $t = 1{,}0801$, $p$ bilateral aproximado basado en distribución $t$ ($gl = 18$) $= 0{,}29436679098630636$.
- **Propuesta de primera versión (Alternativa C):** 16 requisitos incluidos (`RF-01`–`RF-12`, `RC-03`, `RC-06`, `RC-07`, `RC-08`; `102 h`, `263/300 = 87,67 %` votos) y 4 requisitos aplazados (`RC-01`: `10 h / 10 pts`, `RC-02`: `10 h / 11 pts`, `RC-04`: `6 h / 4 pts`, `RC-05`: `16 h / 12 pts`; `42 h` y `37 pts`).

## 3. Comandos de compilación (versión completa, con `img/*.pdf`)

```powershell
pdflatex -interaction=nonstopmode main.tex
bibtex main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex

pdflatex -interaction=nonstopmode entrega_SGA.tex
pdflatex -interaction=nonstopmode entrega_SGA.tex
```
