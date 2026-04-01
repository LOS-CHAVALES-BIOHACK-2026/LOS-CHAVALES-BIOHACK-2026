# SpinaMotion - Sistema de Monitoreo Postural Inteligente 🦴

> **Mayor información en:** [spinamotion.vercel.app](https://spinamotion.vercel.app/)

## 🎯 ¿Qué es?

Sistema que monitorea la distribución de presión en tiempo real para personas que pasan largas periodos sentadas (especialmente usuarios de sillas de ruedas), previniendo úlceras por presión y deterioro postural mediante:

- 🔹 **9 sensores FSR** en matriz 3×3 para medir presión lumbar
- 🔹 **Control PID + sistema neumático** para redistribución activa
- 🔹 **Dashboard web** con alertas y análisis estadístico

---

## 🏗️ Arquitectura Completa del Sistema

```mermaid
flowchart TB
    subgraph Paciente["👤 Paciente"]
        P[Postura en silla]
    end

    subgraph Hardware["⚙️ Hardware (ESP32)"]
        FSR[Matriz FSR 3×3] 
        BARO[4× Sensores Barométricos]
        PID[Control PID]
        NEUM[4× Bombas Neumáticas]
        
        FSR --> ADC[ADC 10-bit]
        BARO --> ADC
        ADC --> FILTRO[Filtro EMA α=0.05-0.2]
        FILTRO --> ESP[ESP32 WROOM]
        ESP --> PID
        PID --> NEUM
        NEUM --> COLCHÓN[Colchón Inteligente]
        COLCHÓN --> P
    end

    subgraph Comunicación["📡 Comunicación"]
        ESP -->|WiFi HTTP POST| API[Backend API]
    end

    subgraph Backend["🔧 Backend"]
        API --> AUTH[Auth JWT]
        API --> PROC[Procesamiento]
        API --> DB[(Base de Datos)]
        
        PROC --> PATRON[Análisis de Patrones]
        PROC --> ALERT[Generador de Alertas]
        
        PATRON -->|Asimetría >30%| ALERT
        PATRON -->|Presión >umbral × tiempo| ALERT
    end

    subgraph Frontend["💻 Dashboard Web"]
        API --> DASH[Visualización Real-time]
        ALERT --> NOTIF[Notificaciones]
        DB --> HIST[Histórico & Reportes PDF]
        
        DASH --> HEAT[Heatmap 3×3]
        DASH --> CP[Centro de Presión]
    end

    subgraph Usuarios["👥 Usuarios Finales"]
        DASH --> MED[Personal de Salud]
        DASH --> PAC[Paciente/Cuidador]
        NOTIF --> MOVIL[Alertas Push/SMS]
    end

    P --> FSR
    P --> BARO
    
    style Hardware fill:#e3f2fd,stroke:#1976d2
    style Backend fill:#e8f5e9,stroke:#388e3c
    style Frontend fill:#fff3e0,stroke:#f57c00
    style ESP fill:#f9f,stroke:#333
    style ALERT fill:#ffcdd2,stroke:#c62828
```

---

## ⚡ Flujo Esencial de Datos

```
Sensores → ESP32 (filtro EMA) → WiFi → Backend → Dashboard
                              ↑
              Alertas si: presión sostenida > umbral 
                         o asimetría > 30%
                         o sin movimiento > tiempo límite
```

---

## 🛠️ Especificaciones Clave

| Parámetro | Valor |
|-----------|-------|
| **Muestreo** | 500 ms |
| **Sensores** | 9× FSR402 + 4× barométricos |
| **Control** | PID con ajuste neumático |
| **Comunicación** | WiFi + HTTP POST + JWT |
| **Actualización UI** | 500 ms en tiempo real |
| **Alimentación** | Batería Li-Po 5V, <500mA |

---

## 📊 Detección de Riesgos (Automática)

El sistema genera alertas cuando detecta:

```
🔴 Presión crítica:  P_sensor > P_umbral durante T > T_max
🔴 Asimetría:        |ΣF_izq - ΣF_der| / ΣF_total > 0.3  
🔴 Inmovilidad:      ΔCentroPresión < ε durante T > límite
```

---

## 🏆 Proyecto BioHack CCM 2026

Desarrollado por **Equipo LOS CHAVALES** (Tec de Monterrey CCM)  
📅 27-28 marzo, 2026 | 👥 JMVL, JYV, AMSL, MASF, DDPT

> 💡 *Tecnología accesible para prevenir complicaciones posturales y mejorar la calidad de vida.*
