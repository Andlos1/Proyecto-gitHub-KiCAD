# KiCad + GitHub
## Descripción:
Este proyecto consiste en la creacion de un proyecto en KiCAD de una PCB del microcontrolador PUYA PY32F002AA15M6TU mediante el uso de un regulador de voltaje, en este caso con el AP2112K-3.3 y subirlo a github. Esto como evaluacion de la capacitacion de GitHub y PCB en KiCad.

## Componentes usados:
### 1.Regulador de voltaje AP2112K-3.3
Es un regulador de voltaje lineal positivo de baja caída (LDO) CMOS fabricado por Diodes Incorporated, diseñado para entregar una salida fija de 3.3 V y hasta 600 mA en un encapsulado compacto SOT-25 (SOT23-5).
  
### Caracteristicas:
  
•Control de encendido (Enable): Incluye un pin EN (activo en alto) que permite apagar el regulador y reducir el consumo en espera a menos de 1 µA
  
•Bajo consumo en reposo: Su corriente quiescente típica es de 55 µA, lo que lo hace ideal para proyectos alimentados con baterías LiPo (3.7 V – 4.2 V)
  
•Baja caída de tensión (Dropout): Requiere apenas ~250 mV típicos (400 mV máx. a 600 mA) por encima de los 3.3 V para mantener la regulación
  
•Protecciones integradas: Cuenta con limitación de corriente por cortocircuito (foldback a 50 mA) y apagado térmico a 160 °C
  
•Estabilidad con capacitores cerámicos: Funciona de forma estable utilizando capacitores cerámicos de baja ESR (típicamente 1 µF a 10 µF en entrada y salida)
  
### 2.Microcontrolador PUYA PY32F002AA15M6TU
Microcontrolador de 32 bits de ultra bajo costo fabricado por Puya Semiconductor con arquitectura ARM Cortex-M0+, diseñado para aplicaciones embebidas compactas y de bajo consumo.
  
### Arquitectura y memoria:

•Núcleo: Procesador ARM Cortex-M0+ de 32 bits con frecuencia máxima de 24 MHz

•Memoria Flash: 20 KB para almacenamiento de programa

•Memoria SRAM: 3 KB

### Alimentación y encapsulado:

•Voltaje de operación: Rango amplio de 1.7 V a 5.5 V (ideal tanto para sistemas de 3.3 V como de 5 V)

•Modos de bajo consumo: Soporta modos Sleep y Stop, además de detección de caída de tensión (BOR) y reinicio por encendido/apagado (POR/PDR)

•Encapsulado: ESSOP-10 (montaje superficial de 10 pines con pad térmico expuesto)

•Temperatura de trabajo: De -40 °C a +85 °C 

### Periféricos y Conectividad

•Pines de E/S (GPIO): 8 pines disponibles (todos configurables como interrupciones externas, con corriente de salida de hasta 8 mA)

•Conversor Analógico-Digital (ADC): 1 módulo de 12 bits con 5 canales externos y 2 canales internos (incluye sensor de temperatura interno)

•Comparadores: 2 comparadores analógicos integrados

•Interfaces de comunicación: 1 USART (con detección automática de baudios), 1 SPI y 1 I2C (soporta modo estándar a 100 kHz y rápido a 400 kHz)

•Temporizadores: 1 timer avanzado de 16 bits (TIM1 con soporte PWM), 1 timer de propósito general de 16 bits (TIM16), 1 timer de bajo consumo (LPTIM para despertar desde modo Stop), SysTick y Watchdog independiente (IWDT)
  
### Sistema de Reloj

•Osciladores internos: RC de alta velocidad (HSI) calibrado a 8 MHz / 24 MHz y RC de baja velocidad (LSI) de 32.768 kHz

•Oscilador externo: Soporte para cristal (HSE) de 4 MHz a 24 MHz

### 3.Headers
Pines de alimentación (+5V), de tierra (GND) y de datos

### 4.Led 
Indicativo de placa alimentada de voltaje

### 5.Boton
Reset para el microcontrolador

### 6.Capacitores de desacople
Para el regulador de voltaje (2 de 1µF) y el microcontrolador (1 de 0.1µF)

### 7.Resitencia
De 220R para el LED
