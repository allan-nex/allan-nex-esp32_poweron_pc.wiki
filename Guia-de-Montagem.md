🛠️ Guia de Montagem – ESP32 Power On PC com Alexa
🔧 Materiais Necessários
ESP32 com USB

Transistor BC337 (ou similar NPN)

Resistor 1kΩ

Fios jumper

Conector ligado ao pino do botão Power da placa-mãe

Fonte 5V USB

Conta Sinric Pro para integração com Alexa

⚡ Esquema Eletrônico

GPIO do ESP32 → Base do transistor (via resistor 1kΩ)

Emissor → GND

Coletor → Pino do botão Power (placa-mãe)

🔌 Funcionamento
Quando o comando Alexa for ativado, o ESP32 aciona o GPIO configurado, simulando um toque no botão de ligar do PC. O transistor funciona como chave eletrônica.

☁️ Integração com Alexa (Sinric Pro)
Crie conta em https://sinric.pro/

Crie um dispositivo tipo "Switch"

Copie Device ID e API Key

Atualize o código com seus dados

Faça upload do código via Arduino IDE

💻 Upload do Código
Conecte o ESP32 via USB

Compile e envie o código localizado em src/main.cpp

Use a Alexa para ligar seu PC com comandos como:

“Alexa, ligar o computador”