# SpinaMotion - Sistema de Monitoreo Postural Inteligente

[![BioHack 2026](https://img.shields.io/badge/BioHack-2026-orange)](https://www.biohackccm.com/)
[![Tec de Monterrey](https://img.shields.io/badge/Tec-de-Monterrey-%2300285C)](https://tec.mx)
[![Equipo](https://img.shields.io/badge/Equipo-LOS%20CHAVALES-blue)]()

## 📋 Descripción General

**SpinaMotion** es un sistema de monitoreo postural diseñado para personas que pasan largas períodos sentadas, especialmente usuarios de sillas de ruedas. El sistema combina hardware de sensores con algoritmos de análisis estadístico para proporcionar retroalimentación en tiempo real y prevenir complicaciones de salud relacionadas con la postura.

### 🎯 Problemática

Las personas con movilidad reducida o que permanecen sentadas por largos períodos enfrentan diversos riesgos de salud:

- **Úlceras por presión**: Lesiones en la piel causadas por presión prolongada
- **Deterioro postural**: Desarrollo de malas posturas que afectan la columna vertebral
- **Disminución de circulación**: Reducción del flujo sanguíneo en zonas de alta presión
- **Molestias y dolor**: Incomodidad general que afecta la calidad de vida

### 💡 Solución

SpinaMotion monitorea continuamente la distribución de presión en la región lumbar mediante:

1. **Matriz de sensores FSR** (Force Sensitive Resistors) dispuestos en cuadrícula 3×3
2. **Sensores barométricos** para medición de presión ambiental
3. **Sistema de ajuste neumático** para redistribución activa de presión
4. **Dashboard web** para visualización y análisis de datos

---

## 🏗️ Arquitectura del Sistema

```mermaid
graph TB
    subgraph Hardware
        A[Matriz FSR 3×3] --> D[ESP32]
        B[Sensores Barométricos] --> D
        C[Sistema Neumático] --> D
    end
    
    subgraph Comunicación
        D -->|WiFi| E[Backend API]
    end
    
    subgraph Backend
        E --> F[Autenticación JWT]
        E --> G[Procesamiento de Datos]
        E --> H[Base de Datos]
    end
    
    subgraph Frontend
        G --> I[Dashboard Web]
        G --> J[Análisis Estadístico]
        G --> K[Generación de Alertas]
    end
    
    subgraph Usuarios
        I --> L[Paciente]
        I --> M[Personal de Salud]
        K --> N[Alertas en Tiempo Real]
    end
```

---

## 🔬 Fundamentos Técnicos

### Sensor FSR (Force Sensitive Resistor)

Los sensores FSR402 son resistores que cambian su resistencia según la fuerza aplicada:

```
R_fsr = f(Fuerza Aplicada)

Donde:
- Sin presión: R_fsr > 10 MΩ
- Con presión: R_fsr disminuye proporcionalmente
- Rango típico: 100g a 10kg de fuerza aplicada
```

**Conversión a valor digital (ADC 10-bit):**

```
Valor_ADC = (V_in / V_ref) × 1023

Donde:
- V_in = Voltaje de entrada del divisor de voltaje
- V_ref = Voltaje de referencia (3.3V para ESP32)
- Rango: 0-1023 unidades
```

### Circuito de Lectura FSR

```mermaid
graph LR
    A[VCC 3.3V] --> B[FSR]
    B --> C[Resistencia Pull-down 10kΩ]
    C --> D[GND]
    B --> E[GPIO ADC ESP32]
    C --> E
```

---

## 🎛️ Control PID para Ajuste Postural

El sistema utiliza un **controlador PID** (Proporcional-Integral-Derivativo) para mantener una distribución óptima de presión.

### Fórmula del Controlador PID

```
u(t) = K_p × e(t) + K_i × ∫e(τ)dτ + K_d × (de/dt)
       └────────────────┘   └────────────┘   └─────────┘
       Término            Término         Término
       Proporcional       Integral        Derivativo
```

**Donde:**
- `u(t)` = Señal de control (salida del PID)
- `e(t)` = Error (diferencia entre presión deseada y actual)
- `K_p` = Ganancia proporcional
- `K_i` = Ganancia integral
- `K_d` = Ganancia derivativa

### Implementación Discreta (para microcontrolador)

```python
# Pseudocódigo de implementación PID discreto

error_anterior = 0
integral = 0

def calcular_pid(presion_deseada, presion_actual, dt):
    global error_anterior, integral
    
    # Calcular error
    error = presion_deseada - presion_actual
    
    # Término Proporcional
    P = K_p * error
    
    # Término Integral (con anti-windup)
    integral = integral + (error * dt)
    integral = max(min(integral, integral_max), -integral_max)
    I = K_i * integral
    
    # Término Derivativo
    derivativo = (error - error_anterior) / dt
    D = K_d * derivativo
    
    # Salida del controlador
    salida = P + I + D
    
    # Actualizar error para siguiente iteración
    error_anterior = error
    
    return salida
```

### Diagrama de Bloques del Sistema de Control

```mermaid
graph TB
    A[Presión Deseada] --> B[Comparador]
    C[Presión Actual] --> B
    B -->|Error et| D[Controlador PID]
    D -->|ut| E[Actuadores Neumáticos]
    E --> F[Colchón Inteligente]
    F --> G[Paciente]
    G --> H[Sensores FSR]
    H --> C
    
    style D fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#bbf,stroke:#333,stroke-width:2px
    style H fill:#bfb,stroke:#333,stroke-width:2px
```

---

## 📊 Procesamiento de Datos

### Filtro EMA (Exponential Moving Average)

Para reducir ruido en las lecturas de sensores:

```
y[n] = α × x[n] + (1 - α) × y[n-1]

Donde:
- y[n] = Valor filtrado actual
- x[n] = Lectura actual del sensor
- y[n-1] = Valor filtrado anterior
- α = Factor de suavizado (0 < α < 1)
  - α cercano a 1: menos suavizado, más respuesta
  - α cercano a 0: más suavizado, menos respuesta
```

**Valores típicos usados:**
```
α = 0.05 a 0.2 para lecturas FSR
α = 0.1 a 0.3 para sensores barométricos
```

### Mapa de Calor de Presión

Los 9 sensores FSR se organizan en una matriz 3×3:

```
┌─────────┬─────────┬─────────┐
│  FSR_11 │  FSR_12 │  FSR_13 │  ← Fila Superior
├─────────┼─────────┼─────────┤
│  FSR_21 │  FSR_22 │  FSR_23 │  ← Fila Media
├─────────┼─────────┼─────────┤
│  FSR_31 │  FSR_32 │  FSR_33 │  ← Fila Inferior
└─────────┴─────────┴─────────┘
```

**Cálculo del centro de presión:**

```
CP_x = (Σ(F_i × x_i)) / ΣF_i
CP_y = (Σ(F_i × y_i)) / ΣF_i

Donde:
- F_i = Fuerza del sensor i
- x_i, y_i = Coordenadas del sensor i
```

---

## 🔄 Flujo de Datos del Sistema

```mermaid
sequenceDiagram
    participant ESP32
    participant WiFi
    participant Backend
    participant DB
    participant Frontend
    
    ESP32->>ESP32: Leer sensores (500ms)
    ESP32->>ESP32: Aplicar filtro EMA
    ESP32->>WiFi: Enviar datos vía HTTP POST
    WiFi->>Backend: Recibir datos
    Backend->>Backend: Validar autenticación
    Backend->>DB: Almacenar lecturas
    Backend->>Backend: Analizar patrones
    Backend->>Frontend: Actualizar dashboard
    Frontend->>Frontend: Renderizar heatmap
    Backend->>Frontend: Generar alertas si necesario
```

---

## 🛠️ Componentes del Hardware

### Lista de Componentes Principales

| Componente | Cantidad | Función |
|------------|----------|---------|
| ESP32 WROOM | 1 | Microcontrolador con WiFi |
| FSR402 | 9 | Sensores de fuerza |
| MPS20N0040D | 4 | Sensores de presión barométrica |
| CD74HC4067 | 1 | Multiplexor 16 canales |
| Módulo Relé | 4 | Control de bombas neumáticas |
| Bombas de Aire | 4 | Sistema neumático |
| Batería Li-Po | 1 | Alimentación portátil |

### Diagrama de Conexiones ESP32

```mermaid
graph TB
    ESP32 --> MUX[Multiplexor CD74HC4067]
    MUX --> FSR1[FSR 1-1]
    MUX --> FSR2[FSR 1-2]
    MUX --> FSR3[FSR 1-3]
    MUX --> FSR4[FSR 2-1]
    MUX --> FSR5[FSR 2-2]
    MUX --> FSR6[FSR 2-3]
    MUX --> FSR7[FSR 3-1]
    MUX --> FSR8[FSR 3-2]
    MUX --> FSR9[FSR 3-3]
    
    ESP32 --> BARO1[Sensor Barométrico 1]
    ESP32 --> BARO2[Sensor Barométrico 2]
    ESP32 --> BARO3[Sensor Barométrico 3]
    ESP32 --> BARO4[Sensor Barométrico 4]
    
    ESP32 --> REL1[Relé Bomba 1]
    ESP32 --> REL2[Relé Bomba 2]
    ESP32 --> REL3[Relé Bomba 3]
    ESP32 --> REL4[Relé Bomba 4]
    
    style ESP32 fill:#f9f,stroke:#333,stroke-width:2px
    style MUX fill:#bbf,stroke:#333,stroke-width:2px
```

---

## 📱 Características del Software

### Dashboard Web

- **Visualización en tiempo real** del mapa de calor de presión
- **Histórico de lecturas** con gráficas de evolución
- **Generación de reportes** en formato PDF para personal médico
- **Sistema de alertas** para patrones posturales anormales
- **Consejos personalizados** basados en análisis estadístico

### Tecnologías Utilizadas

**Frontend:**
- React + TypeScript
- Vite (build tool)
- i18next (internacionalización)
- Framer Motion (animaciones)

**Backend:**
- Node.js + Express
- JWT (autenticación)
- PostgreSQL (base de datos)
- Supabase (backend-as-a-service)

---

## 📈 Análisis Estadístico

### Detección de Patrones Anormales

El sistema identifica situaciones de riesgo mediante:

1. **Umbral de presión sostenida:**
   ```
   Si P_sensor > P_umbral durante T > T_max → ALERTA
   ```

2. **Asimetría postural:**
   ```
   Asimetría = |ΣF_izquierda - ΣF_derecha| / ΣF_total
   
   Si Asimetría > 0.3 → ALERTA (distribución desigual)
   ```

3. **Tiempo sin cambio postural:**
   ```
   Si ΔCP_x < ε y ΔCP_y < ε durante T > T_limite → ALERTA
   ```

### Generación de Consejos Personalizados

```python
def generar_consejo(historial_presion, tiempo_sesion, alertas_previas):
    if tiempo_sesion > 2 horas:
        return "Es recomendable un cambio de posición o descanso"
    
    if alertas_previas > 3:
        return "Se detectaron múltiples episodios de alta presión. Considere ajustar la posición"
    
    if historial_presion['asimetria_promedio'] > 0.25:
        return "Su postura tiende a ser asimétrica. Intente distribuir el peso uniformemente"
    
    return "Su postura se mantiene dentro de parámetros saludables"
```

---

## 🎯 Métricas de Rendimiento

| Métrica | Valor Típico | Unidad |
|---------|--------------|--------|
| Frecuencia de muestreo | 500 | ms |
| Latencia WiFi | 50-200 | ms |
| Resolución ADC | 10 | bits |
| Rango sensores FSR | 0-1023 | unidades ADC |
| Rango sensores barométricos | 0-40 | kPa |
| Consumo promedio | <500 | mA |
| Voltaje de operación | 5 | V DC |

---

## 🏆 Reconocimientos

Este proyecto fue desarrollado para **BioHack CCM 2026**, una competencia de innovación biomédica del Tec de Monterrey Campus Ciudad de México.

**Equipo LOS CHAVALES:**
- Participantes: Estudiantes de ingeniería biomédica
- Mentoría: Profesores y profesionales de la industria
- Duración del evento: 27-28 de marzo, 2026

---

## 📄 Consideraciones Éticas y de Privacidad

### Protección de Datos

- Todos los datos médicos se almacenan de forma encriptada
- Autenticación JWT para acceso seguro
- Cumplimiento con regulaciones de privacidad de datos médicos

### Uso Responsable

- Este sistema es una **herramienta de apoyo**, no reemplaza el criterio médico profesional
- Los reportes generados deben ser interpretados por personal calificado
- Las alertas son preventivas y no constituyen diagnóstico médico

---

## 🤝 Colaboración y Contribuciones

Este proyecto es de código abierto para fines educativos y de investigación. Si estás interesado en:

- **Colaborar en el desarrollo**: Contacta al equipo
- **Implementar en tu institución**: Consulta la documentación técnica
- **Reportar bugs o sugerencias**: Abre un issue en el repositorio

---

## 📞 Contacto

Para más información sobre el proyecto:

- **Email del equipo**: jesusvasquezjr03@hotmail.com
- **BioHack CCM**: https://www.biohackccm.com/
- **Instagram BioHack**: [@biohackccm](https://www.instagram.com/biohackccm)

---

## 📚 Referencias y Recursos

1. **FSR Integration Guide**, Interlink Electronics
2. **PID Control Theory**, Control Systems Engineering, Nise N.S.
3. **ESP32 Technical Reference Manual**, Espressif Systems
4. **Pressure Ulcer Prevention Guidelines**, National Pressure Injury Advisory Panel

---

<div align="center">

**Desarrollado con ❤️ para mejorar la calidad de vida de usuarios de sillas de ruedas**

[BioHack 2026](https://www.biohackccm.com/) | [Tec de Monterrey](https://tec.mx)

</div>
