# 🛰️ Arduino Satellite Simulator

> Simulador educativo de satélite basado en Arduino que reproduce, a pequeña escala, el funcionamiento básico de un sistema espacial real, incluyendo segmento espacial y segmento terrestre.

---

## 📋 Tabla de contenidos

- [Descripción general](#descripción-general)
- [Arquitectura del sistema](#arquitectura-del-sistema)
- [Segmento espacial](#segmento-espacial)
  - [Sensores y subsistemas](#sensores-y-subsistemas)
  - [Simulación de posición orbital](#simulación-de-posición-orbital)
  - [Sistema GPS](#sistema-gps)
  - [Detección de errores](#detección-de-errores)
- [Segmento terrestre](#segmento-terrestre)
  - [Sistema físico de recepción](#sistema-físico-de-recepción)
  - [Aplicación de escritorio](#aplicación-de-escritorio)
- [Stack tecnológico](#stack-tecnológico)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Instalación y configuración](#instalación-y-configuración)
- [Uso](#uso)
- [Documentación y demos](#documentación-y-demos)
- [Equipo](#equipo)

---

## Descripción general

Este proyecto consiste en un simulador de satélite con fines educativos que replica, a escala reducida, los principios de operación de un sistema espacial real. El sistema cubre tanto el **segmento espacial** (la unidad embarcada basada en Arduino con sensores) como el **segmento terrestre** (sistema de recepción físico y aplicación informática de monitorización).

---

## Arquitectura del sistema

```
┌─────────────────────────────────────┐        ┌──────────────────────────────────────────┐
│         SEGMENTO ESPACIAL           │        │           SEGMENTO TERRESTRE             │
│                                     │        │                                          │
│  ┌─────────────┐  ┌──────────────┐  │        │  ┌──────────────┐  ┌─────────────────┐  │
│  │   BME280    │  │  Ultrasonido │  │  ~~~~  │  │ Pantalla     │  │  Aplicación     │  │
│  │ Temp/Hum/  │  │  + Servomotor│  │ Radio  │  │ OLED         │  │  de escritorio  │  │
│  │  Presión   │  │   (180°)     │  │        │  │ (Ground      │  │  (Frontend +    │  │
│  └─────────────┘  └──────────────┘  │        │  │  Track)      │  │   Backend)      │  │
│                                     │        │  └──────────────┘  └─────────────────┘  │
│  ┌─────────────┐  ┌──────────────┐  │        │                                          │
│  │   Módulo   │  │  Medición    │  │        └──────────────────────────────────────────┘
│  │    GPS     │  │  Batería     │  │
│  └─────────────┘  └──────────────┘  │
│                                     │
│  ┌──────────────────────────────┐   │
│  │  Librería de simulación      │   │
│  │  orbital + Checksum base 256 │   │
│  └──────────────────────────────┘   │
└─────────────────────────────────────┘
```

---

## Segmento espacial

### Sensores y subsistemas

#### Sensor BME280
Proporciona mediciones ambientales del entorno del satélite:
- **Temperatura** (°C)
- **Humedad relativa** (%)
- **Presión atmosférica** (hPa)

#### Sensor de ultrasonidos + Servomotor
- El servomotor realiza un **barrido de hasta 180°**.
- El sensor de ultrasonidos mide la distancia a los objetos en cada ángulo del barrido.
- Este conjunto simula un **sistema de exploración del entorno**, análogo a los sistemas de teledetección espacial.

#### Medición del estado de la batería
- Se calcula a partir del voltaje suministrado por una **pila de 9 V**.
- El valor de voltaje se traduce a un **porcentaje de carga**, simulando el nivel de energía disponible en el satélite.
- Permite evaluar la autonomía restante del sistema.

---

### Simulación de posición orbital

El proyecto incluye una **librería personalizada de simulación orbital**, desarrollada conjuntamente por el equipo de estudiantes y el profesorado. Esta librería calcula la posición del satélite como si estuviera describiendo una órbita alrededor de la Tierra, permitiendo representar el *ground track* en tiempo real.

---

### Sistema GPS

Además de la posición simulada, el sistema integra un **módulo GPS** que proporciona la posición real del dispositivo. El usuario puede seleccionar en todo momento el modo de operación:

| Modo | Fuente de posición |
|---|---|
| Simulado | Librería de simulación orbital |
| Real | Módulo GPS |

---

### Detección de errores

Para garantizar la fiabilidad de las comunicaciones, se implementa un sistema de **detección de errores mediante checksum en base 256**. Este mecanismo verifica que los datos recibidos en el segmento terrestre no han sido alterados durante la transmisión.

---

## Segmento terrestre

### Sistema físico de recepción

Incluye una **pantalla OLED** que muestra el *ground track* del satélite sobre un mapa de la Tierra representado mediante un *bitmap*. Sobre este mapa aparece un punto indicando la posición actual del satélite, ya sea simulada o GPS, en función del modo seleccionado.

---

### Aplicación de escritorio

Se ha desarrollado una aplicación informática completa que ofrece las siguientes funcionalidades:

- **Visualización de gráficas** de todas las magnitudes intercambiadas con el satélite.
- **Verificación de integridad** de los datos recibidos (checksum y códigos de error) antes de cualquier procesamiento.
- **Cálculo de estadísticas**, incluyendo medias de las magnitudes monitorizadas.
- **Envío de comandos** al satélite para modificar parámetros de funcionamiento en tiempo real.
- **Configuración de umbrales**: límites superiores e inferiores para cada sensor, con generación de alertas cuando se superan.
- **Representación cartográfica** del *ground track* sobre una imagen detallada y realista de la Tierra.
- **Interfaz de control**: envío de comandos manuales mediante campo de texto (*entry*), botones y menús gráficos.

> ⚠️ Antes de realizar cualquier cálculo o visualización, la aplicación verifica que el **checksum** y los **códigos de error** sean válidos, garantizando la integridad de los datos procesados.

---

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Hardware embarcado | Arduino |
| Sensor ambiental | BME280 |
| Exploración de entorno | Sensor ultrasonidos + Servomotor |
| Posicionamiento | Módulo GPS |
| Pantalla de telemetría | OLED |
| Frontend (aplicación escritorio) | Angular |
| Backend (aplicación escritorio) | Laravel |
| Control de versiones | Git / GitHub |

---

## Estructura del repositorio

```
satellite-simulator/
├── arduino/                  # Código del segmento espacial (Arduino)
│   ├── main/                 # Sketch principal
│   ├── libs/                 # Librería de simulación orbital y checksum
│   └── sensors/              # Módulos de cada sensor
├── frontend/                 # Aplicación Angular (segmento terrestre)
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/   # Gráficas, mapa, panel de control
│   │   │   └── services/     # Comunicación con el backend
│   └── ...
├── backend/                  # API Laravel (segmento terrestre)
│   ├── app/
│   │   ├── Http/Controllers/ # Controladores de datos del satélite
│   │   └── Models/           # Modelos de telemetría
│   ├── routes/
│   └── ...
├── docs/                     # Documentación adicional
└── README.md
```

---

## Instalación y configuración

### Requisitos previos

- Arduino IDE (versión ≥ 1.8)
- Node.js (versión ≥ 18) y Angular CLI
- PHP (versión ≥ 8.1) y Composer
- Librerías Arduino: `Adafruit BME280`, `Adafruit SSD1306`, `TinyGPS++`, `Servo`

### Backend (Laravel)

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

### Frontend (Angular)

```bash
cd frontend
npm install
ng serve
```

### Arduino

1. Abrir el sketch principal en `arduino/main/`.
2. Instalar las librerías necesarias desde el gestor de librerías del IDE.
3. Seleccionar la placa y el puerto serie correspondiente.
4. Compilar y cargar el firmware.

---

## Uso

1. Conectar la unidad Arduino al sistema de alimentación.
2. Lanzar el backend y el frontend según los pasos de instalación.
3. Acceder a la aplicación en `http://localhost:4200`.
4. Seleccionar el **modo de posición** (simulada u GPS) desde la interfaz.
5. Monitorizar en tiempo real la telemetría del satélite: temperatura, humedad, presión, batería y distancias.
6. Enviar comandos al satélite o configurar umbrales de alerta desde los paneles de control.

---

## Documentación y demos

Todo el material del proyecto, incluyendo **vídeos demostrativos** del funcionamiento del sistema, está disponible en este repositorio. En los vídeos se puede observar el uso de los menús, botones y herramientas de la aplicación, así como el comportamiento del satélite simulado en tiempo real.

---

## Equipo

Proyecto desarrollado por el equipo de estudiantes en colaboración con el profesorado, en el marco de un proyecto educativo de sistemas espaciales.

---

*Este proyecto tiene fines exclusivamente educativos.*
