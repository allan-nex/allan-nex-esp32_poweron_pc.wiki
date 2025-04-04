# 🛠️ Montagem Passo a Passo

Este guia mostra como montar o circuito na prática.

---

## 🔧 Materiais

- 1x ESP32 com USB
- 1x Transistor BC337
- 1x Resistor 1kΩ
- Jumpers
- Conector do botão Power (placa-mãe)
- Fonte 5V USB

---

## 🔌 Esquema

Utilize o diagrama disponível em `docs/esquema-pc-alexa.png` no repositório.

- GPIO (ex: D5) → Resistor 1kΩ → Base do BC337
- Emissor → GND
- Coletor → fio do botão Power

---

## 🧪 Teste

1. Suba o código no ESP32
2. Alimente o ESP32 por USB
3. Acesse o Sinric/Alexa e diga "Ligar computador"
4. O transistor fecha o circuito do botão Power
5. PC deve iniciar normalmente

---
