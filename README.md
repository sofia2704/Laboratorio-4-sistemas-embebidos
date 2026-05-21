# Laboratorio 4: Panel de Mensajeria Industrial con Accesso Restringido

## Descripción
Sistema embebido basado en ESP32 que implementa un panel de mensajeria industrial con accesso restringido mediante RFID, comunicacion BLE (Nordic UART Service) y visualizacion LCD.

## Componentes utilizados
- ESP32 Devkit V1
- LCD 16x2 con módulo I2C (PCF8574)
- RTC DS1307
- RFID RC522 (MFRC522)
- LEDs (rojo, verde y azul)
- Buzzer
- Tarjeta/llavero RFID

## Interfaces de comunicación
- **I2C**: LC RTC DS1307
- **SPI**: MFRC522 (RFID)
- ** BLE**: Nordic UART Service (NUS) - Nombre: "PanelHMI"

## Pines utilizados
- **LCD SDA**: GPIO21
- **LCD SCL**: GPIO22
- **RC522 SCK**: GPIO5
- **RC522 MOSI**: GPIO23
- **RC522 MISO**: GPIO19
- **RC522 RST**: GPIO4
- **Led rojo**: GPIO2
- **Led verde**: GPIO12
- **Led azul**: GPIO13
- **Buzzer**: GPIO14

## Estados del sistema
1. **BLOQUEADO**: Panel bloqueado, LED rojo encendido
2. **Acceso concedido**: LED verde, buzzer corto (500ms)
3. **Acceso denegado**: LED rojo parpadea, buzzer largo (2seg)
4. **Activo**: LED azul, recepcion BLE habilitada
5. **Cierre de sesion**: Vuelve a bloqueado
