Welcome to the expresion_genetica_en suelos wiki!

# Metagenómica de suelos y aguas amazónicas afectadas por el petróleo

## 1. Descripción del proyecto

Este proyecto académico tiene como finalidad representar un análisis metagenómico de comunidades microbianas presentes en suelos y aguas de la Amazonía ecuatoriana afectadas por contaminación petrolera.

Se busca explorar microorganismos, genes y rutas metabólicas potencialmente relacionados con la biodegradación de hidrocarburos.

**Nota:** Los datos y resultados de este repositorio son ficticios y tienen fines didácticos.

## 2. Objetivos

### Objetivo general

Representar un flujo de trabajo bioinformático para estudiar microorganismos y genes asociados a la biodegradación de hidrocarburos.

### Objetivos específicos

- Organizar datos metagenómicos.
- Evaluar la calidad de las secuencias.
- Realizar limpieza y filtrado de lecturas.
- Identificar microorganismos potencialmente biodegradadores.
- Investigar genes asociados a la degradación de petróleo.
- Interpretar rutas metabólicas.
- Representar resultados mediante tablas y gráficos.

## 3. Estructura del repositorio

| Directorio | Descripción |
|---|---|
| data/ | Datos originales y procesados. |
| metadata/ | Información descriptiva de las muestras. |
| docs/ | Documentación y metodología. |
| scripts/ | Programas y códigos bioinformáticos. |
| results/ | Resultados del análisis. |

### Organización de resultados

- **tables/**: tablas de microorganismos, genes y abundancia.
- **figures/**: gráficos y visualizaciones.
- **Interpretacion_datos/**: interpretación biológica.
- **quality_control/**: evaluación de calidad de secuencias.
- **sequence_cleaning/**: limpieza y filtrado de lecturas.

## 4. Flujo de trabajo bioinformático

1. Obtención de secuencias metagenómicas en formato FASTQ.
2. Control de calidad mediante FastQC.
3. Limpieza de secuencias mediante Fastp.
4. Identificación taxonómica mediante Kraken2.
5. Análisis funcional de genes.
6. Interpretación biológica.
7. Visualización de resultados.

## 5. Microorganismos de interés

Se consideran los siguientes microorganismos como ejemplos de grupos con potencial biodegradador:

- *Pseudomonas putida*
- *Rhodococcus erythropolis*
- *Acinetobacter* spp.
- *Bacillus* spp.
- *Sphingomonas* spp.
- *Geobacillus* spp.

## 6. Genes asociados a la biodegradación

| Gen | Función |
|---|---|
| alkB | Oxidación de alcanos. |
| CYP153 | Oxidación de alcanos mediante citocromo P450. |
| nahAc | Oxidación inicial del naftaleno. |
| nahH | Ruptura del anillo aromático. |
| catA | Degradación de catecol. |
| xylE | Ruptura de catecol mediante dioxigenasa. |
| bssA | Activación anaerobia del tolueno. |
| assA | Activación anaerobia de alcanos. |
| ladA | Oxidación de alcanos de cadena larga. |
| bphA | Oxidación de bifenilos. |

## 7. Herramientas bioinformáticas

| Herramienta | Aplicación |
|---|---|
| FastQC | Evaluación de calidad. |
| MultiQC | Integración de reportes. |
| Fastp | Limpieza de secuencias. |
| Kraken2 | Clasificación taxonómica. |
| BLAST | Comparación de secuencias. |
| MEGA | Análisis de secuencias. |

## 8. Alcance y limitaciones

Este repositorio representa un ejercicio académico de análisis metagenómico.

Los datos, muestras, estadísticas y resultados son simulados. No representan resultados experimentales ni detecciones confirmadas en ecosistemas específicos de Ecuador.

La identificación de genes y microorganismos debe verificarse mediante secuenciación, anotación funcional y evidencia científica.

## 9. Conclusión

La metagenómica permite explorar la diversidad microbiana y el potencial funcional de comunidades presentes en ambientes contaminados por hidrocarburos.

El estudio de microorganismos, genes y rutas metabólicas constituye una herramienta de interés para investigar alternativas biotecnológicas de biorremediación ambiental.

---

**Proyecto académico | Bioinformática y metagenómica | Ecuador**