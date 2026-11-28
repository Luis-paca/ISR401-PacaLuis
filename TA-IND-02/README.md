# TA-IND-02 (SGA: TA-TAR-02) — Priorización de requisitos con MoSCoW, Kano y votación ponderada *(Versión pública parcial autorizada)*

> **DECLARACIÓN DE ALCANCE PARCIAL:** Esta entrega en el repositorio público corresponde a la **versión pública parcial autorizada** de `TA-IND-02`. Integra únicamente los avances académicos autorizados (fundamentación conceptual, delimitación del dominio N.º 20, 20 requisitos verificables, priorización MoSCoW, instrumentos imprimibles en blanco y diseño metodológico completo de Kano, votación ponderada y correlación de Spearman). **Los resultados provisionales de campo, tablas empíricas, gráficos y propuesta definitiva de primera versión permanecen fuera del repositorio público mientras no se confirme la acreditación documental de los consentimientos informados.** Este trabajo parcial no se presenta como cumplimiento completo de las evidencias de campo.

## 1. Identificación de la actividad

| Campo | Detalle |
| --- | --- |
| **Universidad** | Universidad Técnica Estatal de Quevedo (UTEQ) |
| **Facultad / Carrera** | Facultad de Ciencias de la Computación — Ingeniería de Software |
| **Asignatura / Nivel** | Ingeniería de Requerimientos (`ISR-401`) — 4.º nivel, paralelo B (2026–2027 SPA) |
| **Docente** | Ing. Gleiston Cicerón Guerrero Ulloa, PhD. |
| **Estudiante / Modalidad** | Luis Alberto Paca Pilataza (`lpacap@uteq.edu.ec`) — Individual |
| **Código (guía / SGA)** | `TA-IND-02` / `TA-TAR-02` |
| **Dominio N.º 20** | Tienda de abarrotes: fiado, proveedores y caja |
| **Título del sistema** | *Sistema de gestión de fiado, proveedores y caja para tiendas de abarrotes* |
| **Repositorio oficial** | https://github.com/Luis-paca/ISR401-PacaLuis (rama `main`, carpeta `TA-IND-02/`) |
| **Fechas oficiales SGA** | Inicio: 4 de noviembre de 2026, 11:25 · Vencimiento: 28 de noviembre de 2026, 23:59 |

## 2. Estructura de archivos públicos autorizados en `TA-IND-02/`

```text
TA-IND-02/
├── main.tex                          # Informe técnico IEEEtran (versión pública parcial autorizada)
├── main.pdf                          # PDF compilado (7 páginas, dentro del rango de 6 a 10 páginas)
├── referencias.bib                   # 5 referencias verificadas compatibles con IEEEtran.bst
├── entrega_SGA.tex                   # Fuente LaTeX de la hoja resumen para el SGA
├── entrega_SGA.pdf                   # Hoja de entrega SGA (1 página exacta, URL en una sola línea)
├── README.md                         # Documentación técnica y comandos de compilación
├── datos/
│   ├── requisitos.csv                # 20 requisitos verificables (12 RF + 8 RC cuantificados)
│   ├── moscow.csv                    # Priorización MoSCoW y esfuerzo estimado (144 h)
│   ├── kano_respuestas.csv           # Plantilla vacía (resultados de campo fuera del repo público)
│   ├── kano_resultados.csv           # Plantilla vacía (resultados de campo fuera del repo público)
│   ├── votacion_respuestas.csv       # Plantilla vacía (resultados de campo fuera del repo público)
│   ├── votacion_resultados.csv       # Plantilla vacía (resultados de campo fuera del repo público)
│   └── spearman.csv                  # Plantilla vacía (resultados de campo fuera del repo público)
├── instrumentos/
│   ├── consentimiento_informado.tex  # Plantilla institucional UTEQ en blanco (TA-IND-02-CI-01, v1.0)
│   ├── consentimiento_informado.pdf  # Plantilla en blanco compilada (2 páginas A4)
│   ├── cuestionario_kano.tex         # Cuestionario Kano en blanco (8 características, 16 preguntas)
│   ├── cuestionario_kano.pdf         # Cuestionario en blanco compilado (3 páginas A4)
│   ├── formato_votacion.tex          # Formulario de votación ponderada en blanco (20 reqs, 100 pts)
│   ├── formato_votacion.pdf          # Formulario en blanco compilado (2 páginas A4)
│   └── registro_necesidades.md       # Plantilla base pública (sin contenido privado de E01)
├── evidencias/
│   └── participantes.csv             # Plantilla vacía en el repositorio público
└── img/
    └── .gitkeep                      # Carpeta reservada para figuras cuando se autoricen datos de campo
```

> Las huellas SHA-256 de las evidencias complementarias autorizadas de preparación previa de instrumentos se registran en `../MANIFIESTO.md`. Ningún dato privado, consentimiento sin firma ni derivado de `E01` se incorpora al repositorio público.

## 3. Resumen verificado de avances autorizados

- **Especificación (`datos/requisitos.csv`):** 12 requisitos funcionales (`RF-01`–`RF-12`) en tres módulos (*fiado*, *proveedores* y *caja*), 8 requisitos de calidad cuantificados transversales (`RC-01`–`RC-08`), 2 actores (*propietario* y *vendedor*) y 10 reglas de negocio transversales (`RN-01`–`RN-10`) con ecuaciones de cuadre de caja.
- **Priorización MoSCoW (`datos/moscow.csv`):**

| Categoría | Requisitos | % Requisitos | Esfuerzo estimado | % del esfuerzo total (144 h) |
| --- | ---: | ---: | ---: | ---: |
| **Must (`M`)** | 13 | 65,00 % | 83 h | **57,64 %** |
| **Should (`S`)** | 5 | 25,00 % | 37 h | 25,69 % |
| **Could (`C`)** | 1 | 5,00 % | 8 h | 5,56 % |
| **Won't (`W`)** | 1 | 5,00 % | 16 h | 11,11 % |
| **Total** | **20** | **100,00 %** | **144 h** | **100,00 %** |

- **Escenarios del límite *Must* del 60 %:** el cumplimiento se verifica bajo la interpretación del esfuerzo total estimado de los 20 requisitos evaluados (`83 / 144 = 57,64 % ≤ 60 %`); si se excluyera el requisito *Won't* (`RC-05`, `16 h`), la razón ascendería a `83 / 128 = 64,84 %`.
- **Instrumentos y diseño metodológico:** cuestionario Kano (`C01`–`C08`, 16 preguntas pareadas, 5 opciones estándar, matriz 5×5 y criterio metodológico adoptado `M > O > A > I` con declaración explícita de empates), votación ponderada (20 requisitos, 100 puntos exactos, rangos medios), correlación de rangos de Spearman (correlación de Pearson sobre rangos medios y aproximación bilateral $t$ en `scipy.stats.spearmanr`) y plantilla institucional de consentimiento informado (`TA-IND-02-CI-01`, v1.0).
- **Referencias bibliográficas (`referencias.bib`):** 5 fuentes verificadas citadas en `main.tex` (`[1]` `iso29148_2018`, `[2]` `alhenawi2024survey`, `[3]` `egan2025thp`, `[4]` `barriosipenza2024kano`, `[5]` `scipy_spearmanr`; 3 publicaciones de 2024–2025). Pendiente la consulta directa del texto completo de `[1]`, `[3]` y `[4]` por el estudiante.

## 4. Dependencias y comandos de compilación LaTeX

`TA-IND-02/main.tex` y `TA-IND-02/entrega_SGA.tex` compilan íntegramente utilizando **únicamente los archivos disponibles dentro del repositorio** (`main.tex`, `referencias.bib` y `entrega_SGA.tex`) y una distribución LaTeX estándar con `IEEEtran.cls` y `IEEEtran.bst` (verificado localmente con **MiKTeX 25.12** / `pdflatex` + `bibtex`).

### Paquetes LaTeX requeridos
- **Para `main.tex`:** `IEEEtran`, `inputenc`, `fontenc`, `babel` (`spanish`), `amsmath`, `amssymb`, `booktabs`, `tabularx`, `array`, `cite`, `url`, `hyperref`.
- **Para `entrega_SGA.tex`:** `article`, `inputenc`, `fontenc`, `babel` (`spanish`), `geometry`, `booktabs`, `tabularx`, `array`, `url`, `hyperref`.

### Comandos exactos de compilación (ejecutar desde `TA-IND-02/`)

**1. Informe técnico (`main.tex` -> `main.pdf`, 7 páginas):**
```powershell
pdflatex -interaction=nonstopmode main.tex
bibtex main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

**2. Hoja resumen para el SGA (`entrega_SGA.tex` -> `entrega_SGA.pdf`, 1 página exacta):**
```powershell
pdflatex -interaction=nonstopmode entrega_SGA.tex
pdflatex -interaction=nonstopmode entrega_SGA.tex
```

**3. Instrumentos imprimibles en blanco (ejecutar desde `TA-IND-02/instrumentos/`):**
```powershell
pdflatex -interaction=nonstopmode cuestionario_kano.tex
pdflatex -interaction=nonstopmode formato_votacion.tex
pdflatex -interaction=nonstopmode formato_votacion.tex
pdflatex -interaction=nonstopmode consentimiento_informado.tex
pdflatex -interaction=nonstopmode consentimiento_informado.tex
```

*(Los archivos auxiliares generados por LaTeX como `.aux`, `.log`, `.out`, `.bbl` y `.blg` se ignoran mediante `.gitignore` en la raíz del repositorio).*

## 5. Política de privacidad y actividades pendientes

1. **Anonimización y custodia privada:** Los formularios originales, consentimientos informados y respaldos de campo se mantienen bajo custodia privada en Google Drive institucional y **nunca** se suben a GitHub. Las notas privadas derivadas de `E01` permanecen estrictamente fuera del repositorio público.
2. **Elementos pendientes fuera del repositorio público:** la incorporación definitiva de los resultados provisionales de campo (Kano, votación ponderada, Spearman, gráficos y propuesta de primera versión) permanece condicionada a la acreditación documental de los consentimientos informados y a la revisión final del texto completo de `[1]`, `[3]` y `[4]`.
