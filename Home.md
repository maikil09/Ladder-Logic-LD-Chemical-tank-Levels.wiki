# 🚀 Monitoreo de Niveles de Tanque con PLC (CODESYS + OpenPLC)

## 📑 Índice
- [Objetivo del Proyecto](#objetivo-del-proyecto)
- [Arquitectura del Sistema](#arquitectura-del-sistema)
- [Diseño de Control (IEC-61131-3)](#diseño-de-control-iec-61131-3)
- [Diseño HMI en CODESYS](#diseño-hmi-en-codesys)
- [Validación en OpenPLC + HW](#validación-en-openplc--hw)
- [Mapa de Entradas/Salidas](#mapa-de-entradassalidas)
- [Plan de Pruebas y Evidencias](#plan-de-pruebas-y-evidencias)
- [Resultados y Métricas](#resultados-y-métricas)
- [Troubleshooting](#troubleshooting)
- [BOM](#bom)
- [Video Demo](#video-demo)
- [Referencias](#referencias)

---

## 🎯 Objetivo del Proyecto
(Describe el objetivo general y específicos del proyecto)

---

## 🏗️ Arquitectura del Sistema
(Agrega un diagrama de bloques o descripción de sensores, actuadores y alarmas)

---

## ⚡ Diseño de Control (IEC-61131-3)
(Explica las reglas de control y pega el diagrama Ladder o el pseudocódigo)

---

## 🖥️ Diseño HMI en CODESYS
(Explica las pantallas, los indicadores, botones y colores utilizados en el HMI)

---

## 🔌 Validación en OpenPLC + HW
(Explica el procedimiento de validación con hardware real y cómo se usó OpenPLC)

---

## 📊 Mapa de Entradas/Salidas
| Señal | Dirección | Tipo | Descripción |
|-------|-----------|------|-------------|
| B1    | %I0.0     | DI   | Tank empty |
| B2    | %I0.1     | DI   | Min level  |
| B3    | %I0.2     | DI   | Overflow   |
| Q_BOMBA | %Q0.0   | DO   | Pump relay |

---

## 🧪 Plan de Pruebas y Evidencias
(Lista de casos de prueba, pasos a seguir y evidencias como capturas o resultados)

---

## 📈 Resultados y Métricas
(Agrega resultados medidos: reducción de ciclos de bomba, tiempos de reacción, etc.)

---

## 🛠️ Troubleshooting
(Lista de errores comunes y cómo resolverlos)

---

## 📦 BOM
| Item | Cant | Modelo |
|------|------|--------|
| Sensores flotador | 3 | NPN/NO |
| Relay/SSR | 1 | 24V |
| Fuente DC | 1 | 24V/5A |

---

## 🎥 Video Demo
(Enlace al video de validación en CODESYS y OpenPLC)

---

## 📚 Referencias
- IEC 61131-3  
- Documentación de CODESYS  
- Documentación de OpenPLC  
- LearnChannel TV (diagramas de niveles)

---
