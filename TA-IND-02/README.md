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

**Etapa 2 completada — Infraestructura documental, verificación bibliográfica, plantilla de necesidades reales y URL definitiva configuradas.**

Se dispone de la estructura de directorios, plantillas LaTeX y CSV verificadas, la base bibliográfica inicial con cinco entradas verificadas en `referencias.bib`, la plantilla vacía `instrumentos/registro_necesidades.md` y la URL definitiva del repositorio (`https://github.com/Luis-paca/ISR401-PacaLuis`). **Todavía no se han levantado necesidades reales en campo, ni se han redactado los 20 requisitos, ni se han aplicado MoSCoW, Kano o votación ponderada, ni se han calculado resultados ni compilado los PDF definitivos.**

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
│   └── participantes.csv
└── img/
    └── .gitkeep
```

| Ruta | Propósito |
| --- | --- |
| `main.tex` | Plantilla LaTeX (`IEEEtran`) del informe técnico principal (6 a 10 páginas de contenido en su versión definitiva) con las secciones I a XI y bloque de referencias IEEE. |
| `referencias.bib` | Base bibliográfica BibTeX compatible con `IEEEtran.bst` con cinco referencias verificadas (`iso29148_2018`, `alhenawi2024survey`, `barriosipenza2024kano`, `egan2025thp` y la fuente técnica complementaria `scipy_spearmanr`). |
| `entrega_SGA.tex` | Plantilla LaTeX independiente de una sola página para generar el PDF de entrega en el SGA con datos académicos y la URL definitiva `https://github.com/Luis-paca/ISR401-PacaLuis` en una sola línea. |
| `README.md` | Documentación técnica, estado de avance y guía de reproducibilidad de la actividad `TA-IND-02`. |
| `datos/requisitos.csv` | Registro estructurado de los 20 requisitos (12 funcionales y 8 de calidad cuantificados) conforme a ISO/IEC/IEEE 29148:2018. |
| `datos/moscow.csv` | Clasificación MoSCoW, estimación de esfuerzo en horas y justificación individual por requisito. |
| `datos/kano_respuestas.csv` | Respuestas anonimizadas (funcional y disfuncional) de los participantes reales del cuestionario Kano. |
| `datos/kano_resultados.csv` | Tabulación consolidada de frecuencias por categoría Kano y categoría final asignada a cada característica. |
| `datos/votacion_respuestas.csv` | Distribución individual anonimizada de 100 puntos por cada participante real entre los 20 requisitos. |
| `datos/votacion_resultados.csv` | Puntaje total acumulado y rango promedio obtenido por cada requisito en la votación ponderada. |
| `datos/spearman.csv` | Tabla de cálculo de correlación de rangos de Spearman entre MoSCoW y votación ponderada, incluyendo rangos medios para empates. |
| `instrumentos/cuestionario_kano.tex` | Plantilla imprimible/digital del cuestionario Kano para 8 características (preguntas funcional y disfuncional). |
| `instrumentos/formato_votacion.tex` | Plantilla del formato de votación ponderada de 100 puntos para los 20 requisitos con control de suma exacta. |
| `instrumentos/registro_necesidades.md` | Plantilla vacía para documentar observaciones directas y conversaciones reales en tiendas de abarrotes (fiado, proveedores y caja) de manera anonimizada. |
| `evidencias/participantes.csv` | Registro anonimizado de participantes reales, técnica aplicada, fecha, modalidad de consentimiento e identificador de evidencia en `../MANIFIESTO.md`. |
| `img/.gitkeep` | Marcador de control de versiones para conservar la carpeta destinada a figuras y gráficos generados a partir de los datos reales. |

> Las evidencias de respaldo y sus huellas criptográficas SHA-256 se registrarán en el archivo `../MANIFIESTO.md` ubicado en la raíz del repositorio.

## 5. Registro de avances y actividades pendientes

### Avances completados (Etapas 1 y 2)

- [x] Preparación de la estructura de carpetas, plantillas LaTeX, plantillas CSV vacías, `.gitignore` y `../MANIFIESTO.md` (Etapa 1).
- [x] Investigación y verificación bibliográfica de cinco fuentes (cuatro académicas y una técnica complementaria), incorporadas en `referencias.bib` con claves compatibles con `IEEEtran.bst`.
- [x] Creación del instrumento vacío `instrumentos/registro_necesidades.md` para levantar observaciones y necesidades reales del dominio.
- [x] Corrección y verificación pública de la URL definitiva del repositorio (`https://github.com/Luis-paca/ISR401-PacaLuis`) en `entrega_SGA.tex` y `README.md`.
- [x] Confirmación de las fechas oficiales publicadas en el SGA (inicio: miércoles 4 de noviembre de 2026, 11:25; vencimiento: sábado 28 de noviembre de 2026, 23:59).
- [x] Verificación técnica de compilación de las plantillas LaTeX y de compatibilidad de `referencias.bib` con BibTeX en un directorio temporal externo.

### Actividades pendientes

- [ ] Consultar directamente por el estudiante todas las fuentes en `referencias.bib` (en particular el texto completo de `iso29148_2018` y `egan2025thp`, y verificar si se requiere una fuente estadística adicional para empates en Spearman).
- [ ] Identificación de necesidades reales del dominio N.º 20 mediante observaciones y conversaciones documentadas en `instrumentos/registro_necesidades.md`.
- [ ] Redacción de los 20 requisitos (12 funcionales y 8 de calidad cuantificados) según ISO/IEC/IEEE 29148:2018 en `datos/requisitos.csv`.
- [ ] Priorización MoSCoW en `datos/moscow.csv`, justificando cada requisito y comprobando que los requisitos *Must* no superen el 60 % del esfuerzo total.
- [ ] Elaboración del cuestionario Kano definitivo (`instrumentos/cuestionario_kano.tex`, 8 características) y aplicación a al menos 5 participantes reales.
- [ ] Elaboración del formato de votación ponderada definitivo (`instrumentos/formato_votacion.tex`, 20 requisitos) y aplicación a al menos 3 participantes reales (100 puntos exactos por participante).
- [ ] Recolección y custodia privada de evidencias, registro anonimizado en `evidencias/participantes.csv` y registro de huellas SHA-256 en `../MANIFIESTO.md`.
- [ ] Tabulación de datos reales, cálculo reproducible de la correlación de Spearman (con tratamiento de empates) en `datos/spearman.csv` y comparación de resultados entre MoSCoW, Kano y votación ponderada.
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
