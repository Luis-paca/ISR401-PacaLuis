# TA-IND-02 (SGA: TA-TAR-02) — Priorización de requisitos con MoSCoW, Kano y votación ponderada

## 1. Identificación de la actividad

| Campo | Detalle |
| --- | --- |
| **Universidad** | Universidad Técnica Estatal de Quevedo (UTEQ) |
| **Facultad** | Ciencias de la Computación |
| **Carrera** | Ingeniería de Software |
| **Asignatura** | Ingeniería de Requerimientos (`ISR-401`) |
| **Docente** | Gleiston Cicerón Guerrero Ulloa, PhD. |
| **Estudiante** | Luis Alberto Paca Pilataza |
| **Modalidad** | Individual |
| **Código (guía PDF)** | `TA-IND-02` |
| **Código (SGA)** | `TA-TAR-02` |
| **Actividad** | Trabajo individual: priorización de requisitos con MoSCoW, Kano y votación ponderada |
| **Repositorio oficial** | https://github.com/Luis-paca/ISR401-PacaLuis (rama `main`, carpeta `TA-IND-02/`) |
| **Fecha de inicio** | Miércoles 4 de noviembre de 2026, 11:25 (SGA) |
| **Fecha de vencimiento** | Sábado 28 de noviembre de 2026, 23:59 (fecha oficial publicada en el SGA) |

## 2. Dominio asignado

- **Dominio asignado por el docente:** N.º 20 — Tienda de abarrotes: fiado, proveedores y caja.
- **Título provisional del sistema:** *Sistema de gestión de fiado, proveedores y caja para tiendas de abarrotes*.

## 3. Estado actual

**Etapa 5 completada — Priorización preliminar MoSCoW de los 20 requisitos incorporada en `datos/moscow.csv` y sección V de `main.tex`.**

Se registró la clasificación MoSCoW aprobada por el estudiante, la estimación académica preliminar del esfuerzo en horas y la justificación individual de los 20 requisitos (`RF-01`–`RF-12` y `RC-01`–`RC-08`), verificando correspondencia exacta entre `datos/moscow.csv` y `main.tex`. Los resultados consolidados sobre el total estimado de los 20 requisitos evaluados (**144 horas**, incluido el requisito *Won't*) son: **13 Must (83 h; 57,64 %)**, **5 Should (37 h; 25,69 %)**, **1 Could (8 h; 5,56 %)** y **1 Won't (16 h; 11,11 %)**, cumpliendo el límite metodológico de esfuerzo *Must* $\le 60\,\%$ (distinguiendo el 65,00 % por cantidad de requisitos frente al 57,64 % por esfuerzo). Estas decisiones corresponden a una propuesta académica preliminar y no representan prioridades validadas por participantes reales ni atribuibles a `E01`.

**Distinción de acceso y custodia:** Los archivos técnicos públicos de las Etapas 1, 2, 4 y 5 (`main.tex`, `referencias.bib`, `entrega_SGA.tex`, `README.md`, `datos/requisitos.csv`, `datos/moscow.csv` y las plantillas base vacías) están disponibles en el repositorio público. En contraste, **las evidencias y registros locales derivados de `E01` (`evidencias/E01_entrevista_notas.md` y las actualizaciones locales de `instrumentos/registro_necesidades.md`, `evidencias/participantes.csv` y `../MANIFIESTO.md`) permanecen estrictamente bajo custodia local privada y fuera de commits públicos** mientras no exista autorización confirmada. **Todavía están pendientes el modelo Kano, la votación ponderada, el trabajo de campo con participantes reales, la correlación de Spearman, la comparación crítica entre técnicas, la propuesta de primera versión del sistema y la compilación de los PDF definitivos.**

## 4. Estructura de directorios y propósito de cada archivo

```text
TA-IND-02/
├── main.tex
├── referencias.bib
├── entrega_SGA.tex
├── README.md
├── datos/
│   ├── requisitos.csv
│   ├── moscow.csv
│   ├── kano_respuestas.csv
│   ├── kano_resultados.csv
│   ├── votacion_respuestas.csv
│   ├── votacion_resultados.csv
│   └── spearman.csv
├── instrumentos/
│   ├── cuestionario_kano.tex
│   ├── formato_votacion.tex
│   └── registro_necesidades.md
├── evidencias/
│   ├── E01_entrevista_notas.md   # Solo custodia local privada (NO publicar en GitHub)
│   └── participantes.csv
└── img/
    └── .gitkeep
```

| Ruta | Disponibilidad | Propósito |
| --- | --- | --- |
| `main.tex` | Público | Informe técnico LaTeX (`IEEEtran`, 6 a 10 páginas de contenido en su versión definitiva) con dominio, actores, alcance, 10 reglas de negocio, fórmula de cierre, 20 requisitos (secciones III–IV), priorización MoSCoW con cita verificada a `alhenawi2024survey` (sección V) y secciones pendientes I–II y VI–XI. |
| `referencias.bib` | Público | Base bibliográfica BibTeX compatible con `IEEEtran.bst` con cinco referencias verificadas (`iso29148_2018`, `alhenawi2024survey`, `barriosipenza2024kano`, `egan2025thp` y `scipy_spearmanr`). |
| `entrega_SGA.tex` | Público | Plantilla LaTeX independiente de una sola página para generar el PDF de entrega en el SGA con datos académicos, fechas oficiales del SGA y la URL definitiva `https://github.com/Luis-paca/ISR401-PacaLuis` en una sola línea. |
| `README.md` | Público | Documentación técnica, estado de avance, resumen de resultados verificados y guía de reproducibilidad de `TA-IND-02`. |
| `datos/requisitos.csv` | Público | Especificación de los 20 requisitos (`RF-01`–`RF-12` funcionales y `RC-01`–`RC-08` de calidad cuantificados) con fuente `Propuesta académica del dominio N.º 20` y criterios objetivos de verificación. |
| `datos/moscow.csv` | Público | Clasificación MoSCoW (`M`/`S`/`C`/`W`), estimación preliminar de esfuerzo en horas (144 h totales; 83 h *Must* = 57,64 %) y justificación individual de los 20 requisitos, en correspondencia exacta con `main.tex`. |
| `datos/kano_respuestas.csv` | Público (plantilla) | Respuestas anonimizadas (funcional y disfuncional) de los participantes reales del cuestionario Kano *(pendiente — solo encabezados)*. |
| `datos/kano_resultados.csv` | Público (plantilla) | Tabulación consolidada de frecuencias por categoría Kano y categoría final asignada a cada característica *(pendiente — solo encabezados)*. |
| `datos/votacion_respuestas.csv` | Público (plantilla) | Distribución individual anonimizada de 100 puntos por participante real entre los 20 requisitos *(pendiente — solo encabezados)*. |
| `datos/votacion_resultados.csv` | Público (plantilla) | Puntaje total acumulado y rango promedio obtenido por cada requisito en la votación ponderada *(pendiente — solo encabezados)*. |
| `datos/spearman.csv` | Público (plantilla) | Tabla de cálculo de correlación de rangos de Spearman entre MoSCoW y votación ponderada, incluyendo rangos medios para empates *(pendiente — solo encabezados)*. |
| `instrumentos/cuestionario_kano.tex` | Público (plantilla) | Plantilla imprimible/digital del cuestionario Kano para 8 características (preguntas funcional y disfuncional) *(pendiente de versión definitiva)*. |
| `instrumentos/formato_votacion.tex` | Público (plantilla) | Plantilla del formato de votación ponderada de 100 puntos para los 20 requisitos con control de suma exacta *(pendiente de versión definitiva)*. |
| `instrumentos/registro_necesidades.md` | Plantilla pública / contenido `E01` privado | Plantilla base en el repositorio; **las modificaciones locales derivadas de `E01` se mantienen en custodia local privada y fuera de commits públicos** mientras no exista autorización confirmada. |
| `evidencias/E01_entrevista_notas.md` | **Custodia local privada** | Notas escritas de la entrevista inicial `E01` con `P01` *(uso restringido — **NO publicar en GitHub** mientras no exista autorización expresa)*. |
| `evidencias/participantes.csv` | Plantilla pública / registro `P01` local privado | Registro anonimizado de participantes; la actualización local de `P01` (`2026-11-26`, autorización limitada a toma de notas) permanece en custodia local privada junto con `E01`. |
| `img/.gitkeep` | Público | Marcador de control de versiones para conservar la carpeta destinada a figuras y gráficos generados a partir de los datos reales. |

> Las evidencias de respaldo y sus huellas criptográficas SHA-256 se registran en el archivo `../MANIFIESTO.md` ubicado en la raíz del repositorio.

## 5. Registro de avances y actividades pendientes

### Avances completados (Etapas 1, 2, registro local de E01, Etapa 4 y Etapa 5)

- [x] Preparación de la estructura de carpetas, plantillas LaTeX, plantillas CSV vacías, `.gitignore` y `../MANIFIESTO.md` (Etapa 1).
- [x] Investigación y verificación bibliográfica de cinco fuentes (cuatro académicas y una técnica complementaria), incorporadas en `referencias.bib` con claves compatibles con `IEEEtran.bst` (Etapa 2).
- [x] Corrección y verificación pública de la URL definitiva del repositorio (`https://github.com/Luis-paca/ISR401-PacaLuis`) y confirmación de las fechas oficiales publicadas en el SGA (inicio: 4 de noviembre de 2026, 11:25; vencimiento: 28 de noviembre de 2026, 23:59) (Etapa 2).
- [x] Actualización en custodia local privada de los datos confirmados de `E01`/`P01` (`2026-11-26`, ~25 min, notas escritas sin audio, autorización limitada a toma de notas, sin consentimiento firmado ni autorización de publicación) y huella SHA-256 original en `../MANIFIESTO.md`.
- [x] Definición del alcance académico propuesto e identificación de actores principales (*propietario* y *vendedor*) en `main.tex` (Etapa 4).
- [x] Especificación de 12 requisitos funcionales (`RF-01`–`RF-12`) y 8 requisitos de calidad cuantificados (`RC-01`–`RC-08`), sus criterios objetivos de verificación y justificaciones preliminares (Etapa 4).
- [x] Incorporación de 10 reglas de negocio transversales (`RN-01`–`RN-10`) y fórmula de cierre y cuadre de caja en `main.tex` (Etapa 4).
- [x] Registro de los 20 requisitos en `datos/requisitos.csv`, verificación de correspondencia exacta con `main.tex` y comprobación de compilación LaTeX en directorio temporal externo (Etapa 4).
- [x] Clasificación MoSCoW de los 20 requisitos aprobada por el estudiante (Etapa 5).
- [x] Estimación académica preliminar del esfuerzo en horas para los 20 requisitos (Etapa 5).
- [x] Justificación individual de prioridades (apoyada con IA y sujeta a revisión final del estudiante) (Etapa 5).
- [x] Registro de los resultados en `datos/moscow.csv` e incorporación de la sección V en `main.tex` con correspondencia exacta y verificación de compilación con BibTeX en directorio temporal externo (Etapa 5).
- [x] Verificación del límite del 60 % de esfuerzo *Must* sobre los 20 requisitos evaluados (Etapa 5).

#### Resumen verificado de resultados MoSCoW (Etapa 5)

| Categoría | Cantidad de requisitos | % de requisitos | Esfuerzo estimado | % del esfuerzo total |
| --- | ---: | ---: | ---: | ---: |
| **Must (`M`)** | 13 | 65,00 % | 83 horas | **57,64 %** |
| **Should (`S`)** | 5 | 25,00 % | 37 horas | 25,69 % |
| **Could (`C`)** | 1 | 5,00 % | 8 horas | 5,56 % |
| **Won't (`W`)** | 1 | 5,00 % | 16 horas | 11,11 % |
| **Total** | **20** | **100,00 %** | **144 horas** | **100,00 %** |

- **Porcentaje Must verificado:** `(83 / 144) × 100 = 57,64 % ≤ 60 %`.
- **Nota sobre el denominador:** Las 144 horas corresponden al esfuerzo total estimado de los 20 requisitos evaluados (incluido el requisito *Won't*) y no deben confundirse con el esfuerzo de implementación de la primera versión del sistema.

### Actividades pendientes

- [ ] Obtener y documentar autorización expresa para compartir las notas de `E01` (o mantenerlas definitivamente en custodia privada sin publicarlas).
- [ ] Completar la custodia institucional de las evidencias en Drive institucional compartido con el docente.
- [ ] Consultar directamente por el estudiante todas las fuentes en `referencias.bib` (en particular el texto completo de `iso29148_2018` y `egan2025thp`).
- [ ] Revisión final por el estudiante de las justificaciones individuales e interpretaciones técnicas de MoSCoW (sección V).
- [ ] Elaboración del cuestionario Kano definitivo (`instrumentos/cuestionario_kano.tex`, 8 características).
- [ ] Elaboración del formato de votación ponderada definitivo (`instrumentos/formato_votacion.tex`, 20 requisitos).
- [ ] Trabajo de campo y recolección de respuestas reales con consentimiento verificable (Kano $\ge 5$ participantes reales; votación ponderada $\ge 3$ participantes reales con 100 puntos exactos por participante).
- [ ] Cálculos reproducibles de Kano, votación ponderada y correlación de Spearman (con tratamiento de empates) en `datos/kano_*.csv`, `datos/votacion_*.csv` y `datos/spearman.csv`.
- [ ] Comparación crítica de resultados entre MoSCoW, Kano y votación ponderada.
- [ ] Propuesta de primera versión del sistema y justificación de requisitos excluidos o diferidos.
- [ ] Redacción final del informe en `main.tex` (6 a 10 páginas de contenido), declaración veraz de uso de IA y compilación final de `main.pdf` y `entrega_SGA.pdf` (estrictamente 1 página).

## 6. Dependencias y procedimiento previsto de compilación LaTeX

### Entorno local verificado

Se comprobó localmente la disponibilidad de los siguientes componentes en el equipo de trabajo:

- **Distribución TeX:** MiKTeX 25.12 (`MiKTeX-pdfTeX 4.23`).
- **Compiladores y herramientas detectados:** `pdflatex`, `bibtex`, `biber`, `xelatex`, `lualatex`, `latexmk`.
- **Clase y estilo IEEE verificados:** `IEEEtran.cls` y `IEEEtran.bst`.
- **Paquetes LaTeX requeridos (todos verificados localmente):** `inputenc`, `fontenc`, `babel` (`spanish`), `amsmath`, `amssymb`, `graphicx`, `booktabs`, `tabularx`, `longtable`, `array`, `cite`, `url`, `hyperref`, `geometry`.

### Comandos previstos de compilación

Ejecutar desde el directorio `TA-IND-02/`:

**Informe principal (`main.tex` -> `main.pdf`, una vez incorporadas las citas y referencias reales):**

```bash
pdflatex -interaction=nonstopmode main.tex
bibtex main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

**Hoja resumen para el SGA (`entrega_SGA.tex` -> `entrega_SGA.pdf`):**

```bash
pdflatex -interaction=nonstopmode entrega_SGA.tex
pdflatex -interaction=nonstopmode entrega_SGA.tex
```

**Instrumentos de recolección (ejecutar desde `TA-IND-02/instrumentos/`):**

```bash
pdflatex -interaction=nonstopmode cuestionario_kano.tex
pdflatex -interaction=nonstopmode formato_votacion.tex
pdflatex -interaction=nonstopmode formato_votacion.tex
```

*(Los archivos temporales generados por LaTeX como `.aux`, `.log`, `.out`, `.bbl` y `.blg` están excluidos en el `.gitignore` de la raíz).*

## 7. Política de protección de datos personales

1. **Anonimización estricta en el repositorio público:** En `evidencias/participantes.csv`, `datos/kano_respuestas.csv`, `datos/votacion_respuestas.csv` y en el informe LaTeX únicamente se registran identificadores anonimizados (por ejemplo, `P-01`, `P-02`), roles generales y respuestas codificadas.
2. **Prohibición de datos identificables en Git:** No se subirán nombres completos, números de cédula, teléfonos, correos personales, fotografías identificables, audios/videos sin anonimizar ni formularios originales firmados al repositorio público.
3. **Custodia privada compartida con el docente:** Los consentimientos informados, formularios originales y respaldos completos de campo permanecerán en una carpeta institucional privada compartida exclusivamente con el docente, trazados públicamente únicamente mediante identificador y huella criptográfica SHA-256 en `../MANIFIESTO.md`.

## 8. Instrucciones generales para reproducir los cálculos posteriormente

Todos los archivos en `datos/` emplean codificación **UTF-8** y delimitador coma (`,`). Una vez recolectados los datos reales, los cálculos deberán reproducirse siguiendo estas reglas verificables:

1. **Restricción de esfuerzo MoSCoW (`datos/moscow.csv`):**
   - Calcular $E_{\text{total}} = \sum_{i=1}^{20} \text{esfuerzo\_horas}_i$ y $E_{\text{Must}} = \sum_{i \in \text{Must}} \text{esfuerzo\_horas}_i$.
   - Verificar explícitamente que $(E_{\text{Must}} / E_{\text{total}}) \times 100 \le 60\,\%$.
2. **Evaluación del modelo Kano (`datos/kano_respuestas.csv` -> `datos/kano_resultados.csv`):**
   - Cruzar cada par `(respuesta_funcional, respuesta_disfuncional)` mediante la matriz estándar de evaluación Kano para clasificar cada respuesta en Básico (M), Desempeño (O), Atractivo (A), Indiferente (I), Inverso (R) o Cuestionable (Q).
   - Contabilizar frecuencias por característica y determinar `categoria_final` aplicando la regla de mayoría y, en caso de empate, la regla jerárquica estándar ($M > O > A > I$) documentada en el informe.
3. **Votación ponderada (`datos/votacion_respuestas.csv` -> `datos/votacion_resultados.csv`):**
   - Verificar que para cada `id_participante`, $\sum_{i=1}^{20} \text{puntos\_asignados}_i = 100$ con enteros no negativos.
   - Sumar `puntaje_total` por requisito y calcular `rango_promedio` asignando rangos medios (*midranks*) en caso de empates.
4. **Correlación de Spearman con tratamiento de empates (`datos/spearman.csv`):**
   - Mapear las categorías MoSCoW a una escala ordinal numérica explícitamente documentada (`valor_moscow`, por ejemplo: Must = 4, Should = 3, Could = 2, Won't = 1).
   - Asignar rangos medios (`rango_moscow` y `rango_votacion`) considerando todos los empates.
   - Calcular el coeficiente de correlación de rangos de Spearman ($\rho$) utilizando la correlación de Pearson sobre los vectores de rangos medios (equivalente a la fórmula con corrección por empates), evitando aplicar la fórmula simplificada sin corrección cuando existan empates.
5. **Verificación de integridad de evidencias (`../MANIFIESTO.md`):**
   - Calcular las huellas SHA-256 en Windows PowerShell mediante `Get-FileHash <ruta_archivo> -Algorithm SHA256` (o `sha256sum <ruta_archivo>` en entornos POSIX) antes de registrar cada evidencia real.
