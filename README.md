# Sistema de Diagnóstico Predictivo para Rodamientos Industriales

![Análisis diferencial](output.png)

---

## Descripción

Sistema de diagnóstico basado en IA para detección temprana de fallos en rodamientos industriales mediante análisis de señales de vibración.  

ESCOM - IPN | Aplicación de IA a Sistemas Embebidos | Christian Alfredo Gutiérrez Cuello | Grupo 7BM2

---

## Objetivo

Clasificar el estado de salud de rodamientos en tres categorías:

- C0: Estado Sano  
- C1: Estado de Alerta (degradación inicial)  
- C2: Fallo Crítico  

---

## Dataset

- Fuente: Repositorio IMS - Universidad de Cincinnati (NASA)  
- Experimento: Test No. 3 (31 días de operación continua)  
- Datos: 4,448 archivos de vibración  
- Muestreo: 20 kHz, 20,480 puntos por archivo  

---

## Características Extraídas

Después de análisis con Random Forest, se seleccionaron 3 características óptimas:

| Característica      | Descripción                              | Métrica / Uso                  |
|--------------------|-----------------------------------------|--------------------------------|
| RMS (Energía global) | Magnitud del fallo                     | Indicador general              |
| Envelope Peak       | Demodulación Hilbert (causa mecánica)   | Detección de defectos          |
| Wavelet Entropy     | Complejidad de señal                     | Detección temprana             |

---

## Resultados

| Métrica                  | Valor                        |
|---------------------------|-----------------------------|
| Exactitud Global          | 98%                         |
| Estado Normal             | Precision 99%, Recall 100%  |
| Estado Alerta             | F1-Score 93%                |
| Estado Fallo              | F1-Score 71%                |

- Cero falsas alarmas en operación normal  
- 91% de detección en degradación temprana  

---

## Tecnologías

- Python 3.x  
- scipy (procesamiento de señales)  
- PyWavelets (análisis wavelet)  
- scikit-learn (ML)  
- pandas / numpy  

---

## Hallazgos Clave

- La frecuencia de fallo (236 Hz) queda enmascarada en FFT convencional  
- La energía del defecto se concentra en banda 3–4.5 kHz  
- La entropía disminuye durante el fallo (comportamiento contraintuitivo)  
- RMS permanece estable durante 90% de la vida útil  

---
