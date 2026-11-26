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
| **Fecha límite** | **Pendiente de confirmación** (discrepancia detectada: el SGA indica 28 de noviembre de 2026 y la guía PDF indica 5 de diciembre de 2026) |

## 2. Dominio asignado

- **Dominio asignado por el docente:** N.º 20 — Tienda de abarrotes: fiado, proveedores y caja.
- **Título provisional del sistema:** *Sistema de gestión de fiado, proveedores y caja para tiendas de abarrotes*.

## 3. Estado actual

**Etapa 1 — Infraestructura documental y plantillas técnicas preparadas.**

Se ha creado la estructura de directorios, las plantillas LaTeX base, la plantilla bibliográfica comentada, los archivos CSV con únicamente sus encabezados y el manifiesto de evidencias en la raíz. **No se han redactado todavía los requisitos definitivos, ni se han aplicado instrumentos a participantes reales, ni se han calculado resultados ni compilado los PDF finales.**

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
│   └── formato_votacion.tex
├── evidencias/
│   └── participantes.csv
└── img/
    └── .gitkeep
```

| Ruta | Propósito |
| --- | --- |
| `main.tex` | Plantilla LaTeX (`IEEEtran`) del informe técnico principal (6 a 10 páginas de contenido en su versión definitiva) con las secciones I a XI y bloque de referencias IEEE. |
| `referencias.bib` | Plantilla bibliográfica BibTeX para registrar únicamente fuentes reales y verificadas en formato IEEE (mínimo 3 referencias; al menos 2 de los últimos cinco años). |
| `entrega_SGA.tex` | Plantilla LaTeX independiente de una sola página para generar el PDF de entrega en el SGA con datos académicos y la URL completa del repositorio en una sola línea. |
| `README.md` | Documentación técnica y de reproducibilidad de la actividad `TA-IND-02`. |
| `datos/requisitos.csv` | Registro estructurado de los 20 requisitos (12 funcionales y 8 de calidad cuantificados) conforme a ISO/IEC/IEEE 29148:2018. |
| `datos/moscow.csv` | Clasificación MoSCoW, estimación de esfuerzo en horas y justificación individual por requisito. |
| `datos/kano_respuestas.csv` | Respuestas anonimizadas (funcional y disfuncional) de los participantes reales del cuestionario Kano. |
| `datos/kano_resultados.csv` | Tabulación consolidada de frecuencias por categoría Kano y categoría final asignada a cada característica. |
| `datos/votacion_respuestas.csv` | Distribución individual anonimizada de 100 puntos por cada participante real entre los 20 requisitos. |
| `datos/votacion_resultados.csv` | Puntaje total acumulado y rango promedio obtenido por cada requisito en la votación ponderada. |
| `datos/spearman.csv` | Tabla de cálculo de correlación de rangos de Spearman entre MoSCoW y votación ponderada, incluyendo rangos medios para empates. |
| `instrumentos/cuestionario_kano.tex` | Plantilla imprimible/digital del cuestionario Kano para 8 características (preguntas funcional y disfuncional). |
| `instrumentos/formato_votacion.tex` | Plantilla del formato de votación ponderada de 100 puntos para los 20 requisitos con control de suma exacta. |
| `evidencias/participantes.csv` | Registro anonimizado de participantes reales, técnica aplicada, fecha, modalidad de consentimiento e identificador de evidencia en `../MANIFIESTO.md`. |
| `img/.gitkeep` | Marcador de control de versiones para conservar la carpeta destinada a figuras y gráficos generados a partir de los datos reales. |

> Las evidencias de respaldo y sus huellas criptográficas SHA-256 se registrarán en el archivo `../MANIFIESTO.md` ubicado en la raíz del repositorio.

## 5. Actividades pendientes

- [ ] Confirmar con el docente la fecha límite oficial de entrega (SGA: 28 de noviembre de 2026 vs. guía PDF: 5 de diciembre de 2026).
- [ ] Relevar el contexto real del dominio N.º 20 y redactar los 20 requisitos (12 funcionales y 8 de calidad cuantificados) según ISO/IEC/IEEE 29148:2018 en `datos/requisitos.csv`.
- [ ] Aplicar la clasificación MoSCoW en `datos/moscow.csv`, justificando cada requisito y comprobando que los requisitos *Must* no superen el 60 % del esfuerzo total.
- [ ] Completar `instrumentos/cuestionario_kano.tex` (8 características) y `instrumentos/formato_votacion.tex` (20 requisitos).
- [ ] Aplicar el cuestionario Kano a un mínimo de 5 participantes reales y la votación ponderada de 100 puntos a un mínimo de 3 participantes reales, resguardando consentimientos originales en la carpeta institucional privada.
- [ ] Registrar participantes anonimizados en `evidencias/participantes.csv` y las evidencias con huella SHA-256 en `../MANIFIESTO.md`.
- [ ] Tabular datos reales en `datos/*.csv`, ejecutar cálculos reproducibles (Kano, votación ponderada y correlación de Spearman con tratamiento de empates) y generar figuras en `img/`.
- [ ] Investigar y verificar personalmente al menos 3 referencias bibliográficas reales (al menos 2 de los últimos 5 años) e incorporarlas en `referencias.bib`.
- [ ] Redactar el contenido completo de las secciones I a XI de `main.tex` (6 a 10 páginas de contenido), incluyendo la propuesta de primera versión, justificación de excluidos y declaración veraz de uso de IA.
- [ ] Compilar las versiones definitivas de `main.pdf` y `entrega_SGA.pdf` (estrictamente 1 página), verificar el repositorio y realizar el envío en el SGA.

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
