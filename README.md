# 📡 ESP32 Master — Monitoramento DHT22 com LCD I2C e Bluetooth (JSON)

Firmware desenvolvido em C++ para **ESP32** atuando como **Bluetooth Master (SPP)**. O sistema realiza a leitura de temperatura e umidade com um sensor **DHT22**, exibe os dados em um display **LCD 20x4 I2C** e envia os valores serializados em formato **JSON** para um ESP32 Slave via Bluetooth.

## ✨ Funcionalidades

- **Leitura não bloqueante:** Coleta de dados a cada 2 segundos utilizando `millis()` (sem travar o loop com `delay`).
- **Atualização inteligente do LCD:** O display só é atualizado quando há variação real na temperatura ou umidade, evitando *flickering* (piscadas na tela).
- **Serialização em JSON:** Empacotamento estruturado dos dados (`temperatura_c`, `temperatura_f` e `umidade`) com a biblioteca `ArduinoJson`.
- **Comunicação Bluetooth Master:** Conexão direta ao endereço MAC do dispositivo Slave e envio contínuo dos pacotes JSON.
- **Ponte Serial ↔ Bluetooth:** Permite enviar e receber mensagens de texto diretamente pelo Monitor Serial.

## 🛠️ Hardware Utilizado

- 1x **ESP32**
- 1x **Sensor DHT22** (conectado ao pino `GPIO 5`)
- 1x **Display LCD 20x4 com módulo I2C** (endereço `0x27`)

## 📚 Bibliotecas Necessárias

- `ArduinoJson`
- `LiquidCrystal_I2C`
- `BluetoothSerial` (nativa do core ESP32)
- `DHT sensor library` (Adafruit)

## 📦 Formato do JSON Enviado

A cada intervalo de 2 segundos, o Master transmite o seguinte pacote via Bluetooth e Serial:

```json
{
  "temperatura_c": 25.4,
  "temperatura_f": 77.7,
  "umidade": 60.2
}
