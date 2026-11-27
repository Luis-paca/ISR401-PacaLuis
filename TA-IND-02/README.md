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

**Etapa 4 completada — Especificación de los 20 requisitos (propuesta académica del dominio N.º 20) incorporada en `datos/requisitos.csv` y `main.tex`.**

Se definieron el alcance, los actores principales (*propietario* y *vendedor*), las 10 reglas de negocio transversales (`RN-01`–`RN-10`), la fórmula de cierre y cuadre de caja, los 12 requisitos funcionales (`RF-01`–`RF-12`), los 8 requisitos de calidad cuantificados (`RC-01`–`RC-08`), sus criterios objetivos de verificación y las justificaciones preliminares de los umbrales de calidad, verificando correspondencia exacta entre `datos/requisitos.csv` y `main.tex`. **Los archivos locales con notas o contenido derivado de `E01` permanecen en custodia local privada y fuera de commits públicos mientras no exista autorización confirmada. Todavía no se han aplicado MoSCoW, Kano, votación ponderada ni Spearman, ni se han validado los requisitos con participantes reales ni compilado los PDF definitivos.**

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

| Ruta | Propósito |
| --- | --- |
| `main.tex` | Plantilla LaTeX (`IEEEtran`) del informe técnico principal (6 a 10 páginas de contenido en su versión definitiva) con alcance, actores, 10 reglas de negocio, fórmula de cierre, los 20 requisitos (Tablas I–IX) sin datos restringidos de `E01`, secciones pendientes V–XI y referencias IEEE. |
| `referencias.bib` | Base bibliográfica BibTeX compatible con `IEEEtran.bst` con cinco referencias verificadas (`iso29148_2018`, `alhenawi2024survey`, `barriosipenza2024kano`, `egan2025thp` y la fuente técnica complementaria `scipy_spearmanr`). |
| `entrega_SGA.tex` | Plantilla LaTeX independiente de una sola página para generar el PDF de entrega en el SGA con datos académicos, fechas oficiales del SGA y la URL definitiva `https://github.com/Luis-paca/ISR401-PacaLuis` en una sola línea. |
| `README.md` | Documentación técnica, estado de avance y guía de reproducibilidad de la actividad `TA-IND-02`. |
| `datos/requisitos.csv` | Especificación de los 20 requisitos (`RF-01`–`RF-12` funcionales y `RC-01`–`RC-08` de calidad cuantificados) con fuente `Propuesta académica del dominio N.º 20` y criterios objetivos de verificación. |
| `datos/moscow.csv` | Clasificación MoSCoW, estimación de esfuerzo en horas y justificación individual por requisito *(actualmente solo encabezados)*. |
| `datos/kano_respuestas.csv` | Respuestas anonimizadas (funcional y disfuncional) de los participantes reales del cuestionario Kano *(actualmente solo encabezados)*. |
| `datos/kano_resultados.csv` | Tabulación consolidada de frecuencias por categoría Kano y categoría final asignada a cada característica *(actualmente solo encabezados)*. |
| `datos/votacion_respuestas.csv` | Distribución individual anonimizada de 100 puntos por cada participante real entre los 20 requisitos *(actualmente solo encabezados)*. |
| `datos/votacion_resultados.csv` | Puntaje total acumulado y rango promedio obtenido por cada requisito en la votación ponderada *(actualmente solo encabezados)*. |
| `datos/spearman.csv` | Tabla de cálculo de correlación de rangos de Spearman entre MoSCoW y votación ponderada, incluyendo rangos medios para empates *(actualmente solo encabezados)*. |
| `instrumentos/cuestionario_kano.tex` | Plantilla imprimible/digital del cuestionario Kano para 8 características (preguntas funcional y disfuncional). |
| `instrumentos/formato_votacion.tex` | Plantilla del formato de votación ponderada de 100 puntos para los 20 requisitos con control de suma exacta. |
| `instrumentos/registro_necesidades.md` | Plantilla de registro de necesidades *(las modificaciones locales derivadas de `E01` deben mantenerse en custodia local privada y fuera de commits públicos mientras no exista autorización confirmada)*. |
| `evidencias/E01_entrevista_notas.md` | Notas escritas de la entrevista inicial `E01` con `P01` *(**uso restringido — solo custodia local privada; NO incluir en commits públicos** mientras no exista autorización para compartir respuestas)*. |
| `evidencias/participantes.csv` | Registro anonimizado de participantes reales (incluye a `P01` con fecha `2026-11-26` y autorización limitada a toma de notas, sin contabilizarlo en Kano ni votación ponderada). |
| `img/.gitkeep` | Marcador de control de versiones para conservar la carpeta destinada a figuras y gráficos generados a partir de los datos reales. |

> Las evidencias de respaldo y sus huellas criptográficas SHA-256 se registran en el archivo `../MANIFIESTO.md` ubicado en la raíz del repositorio.

## 5. Registro de avances y actividades pendientes

### Avances completados (Etapas 1, 2, registro local de E01 y Etapa 4)

- [x] Preparación de la estructura de carpetas, plantillas LaTeX, plantillas CSV vacías, `.gitignore` y `../MANIFIESTO.md` (Etapa 1).
- [x] Investigación y verificación bibliográfica de cinco fuentes (cuatro académicas y una técnica complementaria), incorporadas en `referencias.bib` con claves compatibles con `IEEEtran.bst` (Etapa 2).
- [x] Corrección y verificación pública de la URL definitiva del repositorio (`https://github.com/Luis-paca/ISR401-PacaLuis`) y confirmación de las fechas oficiales publicadas en el SGA (inicio: 4 de noviembre de 2026, 11:25; vencimiento: 28 de noviembre de 2026, 23:59) (Etapa 2).
- [x] Actualización en custodia local privada de los datos confirmados de `E01`/`P01` (`2026-11-26`, ~25 min, notas escritas sin audio, autorización limitada a toma de notas, sin consentimiento firmado ni autorización de publicación) y huella SHA-256 original en `../MANIFIESTO.md`.
- [x] Definición del alcance académico propuesto e identificación de actores principales (*propietario* y *vendedor*) en `main.tex` (Etapa 4).
- [x] Especificación de 12 requisitos funcionales (`RF-01`–`RF-12`) y 8 requisitos de calidad cuantificados (`RC-01`–`RC-08`), sus criterios objetivos de verificación y justificaciones preliminares (Etapa 4).
- [x] Incorporación de 10 reglas de negocio transversales (`RN-01`–`RN-10`) y fórmula de cierre y cuadre de caja en `main.tex` (Etapa 4).
- [x] Registro de los 20 requisitos en `datos/requisitos.csv`, verificación de correspondencia exacta con `main.tex` y comprobación de compilación LaTeX en directorio temporal externo (Etapa 4).

### Actividades pendientes

- [ ] Obtener y documentar autorización expresa para compartir las notas de `E01` (o mantenerlas definitivamente en custodia privada sin publicarlas).
- [ ] Completar la custodia institucional de las evidencias en Drive institucional compartido con el docente.
- [ ] Consultar directamente por el estudiante todas las fuentes en `referencias.bib` (en particular el texto completo de `iso29148_2018` y `egan2025thp`).
- [ ] Priorización MoSCoW en `datos/moscow.csv`, justificando cada requisito y comprobando que los requisitos *Must* no superen el 60 % del esfuerzo total.
- [ ] Elaboración del cuestionario Kano definitivo (`instrumentos/cuestionario_kano.tex`, 8 características).
- [ ] Elaboración del formato de votación ponderada definitivo (`instrumentos/formato_votacion.tex`, 20 requisitos).
- [ ] Recolección de respuestas reales y validación con participantes con consentimiento verificable (Kano $\ge 5$ participantes reales; votación ponderada $\ge 3$ participantes reales con 100 puntos exactos por participante).
- [ ] Cálculos reproducibles y cálculo de la correlación de Spearman (con tratamiento de empates) en `datos/spearman.csv`.
- [ ] Comparación crítica de resultados entre MoSCoW, Kano y votación ponderada.
- [ ] Propuesta de primera versión del sistema y justificación de requisitos excluidos.
- [ ] Redacción del informe definitivo en `main.tex` (6 a 10 páginas de contenido), declaración veraz de uso de IA y compilación final de `main.pdf` y `entrega_SGA.pdf` (estrictamente 1 página).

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
