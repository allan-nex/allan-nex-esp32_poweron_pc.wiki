# 🔌 Integração com Sinric Pro e Alexa

Este guia mostra como configurar o Sinric Pro e integrar com a Alexa para controlar o ESP32 remotamente.

---

## 💡 O que é o Sinric Pro?

O Sinric Pro é uma plataforma que permite conectar dispositivos como ESP32 à Alexa sem necessidade de servidores próprios.

- ✅ **Plano gratuito** permite até 3 dispositivos
- 🔒 Sem necessidade de cartão de crédito
- 🌐 Integração direta com Alexa via skill oficial

---

## 1️⃣ Criar Conta no Sinric Pro

1. Acesse [https://sinric.pro](https://sinric.pro)
2. Clique em **Sign Up**
3. Cadastre-se com seu e-mail e senha

---

## 2️⃣ Adicionar um Dispositivo

1. No dashboard, clique em **Devices**
2. Selecione **"Add Device"**
3. Preencha os dados:
   - **Name:** Computador
   - **Type:** Switch
4. Clique em **Save**

---

## 3️⃣ Obter as Credenciais

1. Vá até **Credentials** no menu lateral
2. Anote:
   - **App Key**
   - **App Secret**
   - **Device ID** (do seu dispositivo recém-criado)

---

## 4️⃣ Integrar com Alexa

1. No aplicativo da Alexa:
   - Vá em **Mais** → **Skills e Jogos**
2. Busque por **Sinric Pro**
3. Toque em **Ativar**
4. Faça login com seu e-mail e senha do Sinric Pro
5. Diga à Alexa:  
   > "Alexa, descobrir dispositivos"

---

## 5️⃣ Configurar o ESP32

### ⚙️ Arduino IDE

1. Instale a [Arduino IDE](https://www.arduino.cc/en/software)
2. Adicione o ESP32:
   - Vá em **Preferências**
   - Adicione esta URL em "Gerenciador de Placas":
     ```
     https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
     ```

### 📦 Instale as bibliotecas:

- **SinricPro**
- **WebSockets**
- **ArduinoJson**

### 🧠 Substitua no código:

```cpp
#define WIFI_SSID         "SeuWiFi"
#define WIFI_PASS         "SenhaDoWiFi"
#define APP_KEY           "SeuAppKey"
#define APP_SECRET        "SeuAppSecret"
#define DEVICE_ID         "SeuDeviceID"
