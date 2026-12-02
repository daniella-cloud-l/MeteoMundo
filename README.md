# MeteoMundo – Estação Meteorológica Local via WiFi

| | |
|---|---|
| **Autor** | Daniella Marilde Chicavele (n.º 2023250418) |
| **Versão** | 0.3.0 |
| **Data da versão** | 02/12/2026 |
| **Unidade curricular** | Projeto I (2026/2027) |
| **Repositório** | https://github.com/UTILIZADOR/MeteoMundo *(substituir pelo link real)* |

## Descrição

O MeteoMundo é uma estação meteorológica local com ESP32-C6. Mede temperatura, humidade e pressão no local onde está, mostra os valores e um gráfico num ecrã TFT e, por WiFi, vai buscar o tempo de outras cidades à API Open-Meteo para o comparar com a medição local.

O sistema tem dois nós:

- **Nó 1 (estação, `no1_estacao/`):** sensor, ecrã e três botões. Mede, mostra e consulta a API. *(funcional)*
- **Nó 2 (servidor, `no2_servidor/`):** recebe as leituras do Nó 1 por ESP-NOW e mostra-as numa página web na rede local. *(por fazer)*

### Estado das atividades

| Atividade | Descrição | Estado |
|---|---|---|
| A1 | Especificações, MoSCoW e Gantt | feito |
| A2 | Medição local (AHT20 + BMP280) | feito |
| A3 | Interface no ecrã TFT (valores e gráfico) | feito |
| A4 | WiFi, API e botões (várias cidades) | em teste |
| A5 | ESP-NOW e página web (Nó 2) | por fazer |
| A6 | Integração e testes | por fazer |
| A7 | Relatório, vídeo e demonstração | por fazer |

## Estrutura do repositório

```
MeteoMundo/
├── README.md
├── .gitignore
├── docs/               relatório, Gantt (Excel), MoSCoW, fotos e vídeos de prova
├── no1_estacao/        código do Nó 1 (sensor, ecrã, botões, WiFi/API)
├── no2_servidor/       código do Nó 2 (ESP-NOW + página web)
└── testes/             programas de teste (scanner I2C, ecrã)
```

## Pré-requisitos

### Material

| Componente | Quantidade |
|---|---|
| ESP32-C6 (DevKitM-1) | 1 (+ 1 para o Nó 2) |
| Módulo AHT20 + BMP280 (I2C) | 1 |
| Ecrã TFT ST7735 160x128 (SPI) | 1 |
| Botões de pressão | 3 |
| Breadboard e fios | 1 conjunto |

### Software e dependências

- Arduino IDE 2.x
- Pacote de placas **esp32 da Espressif, versão 3.0 ou superior**, com a placa **ESP32C6 Dev Module**
- Bibliotecas (Gestor de Bibliotecas do Arduino IDE):
  - Adafruit GFX
  - Adafruit ST7735 and ST7789
  - Adafruit AHTX0
  - Adafruit BMP280 Library
  - ArduinoJson (versão 7)
- Uma rede WiFi de **2.4 GHz** (o hotspot do telemóvel serve)

## Instalação

1. Clonar o repositório: `git clone https://github.com/UTILIZADOR/MeteoMundo.git`
2. Na pasta `no1_estacao/`, copiar `segredos_exemplo.h` para `segredos.h` e preencher o nome e a password da rede WiFi. O ficheiro `segredos.h` não é enviado para o GitHub (está no `.gitignore`).
3. Abrir `no1_estacao/no1_estacao.ino` no Arduino IDE.
4. Escolher a placa **ESP32C6 Dev Module** e a porta COM da entrada **UART** do ESP32-C6.
5. Compilar e carregar.

### Ligações do Nó 1

| Módulo | Pino do módulo | ESP32-C6 |
|---|---|---|
| Sensor AHT20 + BMP280 | VCC / GND | 3V3 / GND |
| | SDA | GPIO 21 |
| | SCL | GPIO 22 |
| Ecrã ST7735 | VCC, LED, RESET | 3V3 |
| | GND | GND |
| | CS | GPIO 5 |
| | A0 (DC) | GPIO 4 |
| | SDA (MOSI) | GPIO 23 |
| | SCK | GPIO 18 |
| Botão 1 (cidade) | – | GPIO 6 e GND |
| Botão 2 (vista) | – | GPIO 7 e GND |
| Botão 3 (variável do gráfico) | – | GPIO 8 e GND |

Os botões usam a resistência interna (`INPUT_PULLUP`), por isso não precisam de resistências. O GPIO 8 é um pino de arranque: não carregar no botão 3 ao ligar ou ao dar reset.

## Como começar

1. Ligar o ESP32-C6 por USB (entrada UART) e abrir o Monitor Série a 115200.
2. No arranque o ecrã mostra "A ligar ao WiFi...", depois os valores locais. O cabeçalho indica `WiFi OK` (verde) ou `OFFLINE` (vermelho).
3. Usar os botões para mudar de cidade, de vista e de gráfico.

### Modos de funcionamento

| Modo | Como se ativa | O que mostra |
|---|---|---|
| Vista 1 – Local | botão 2 | temperatura, humidade, pressão e gráfico do histórico |
| Vista 2 – Cidade | botão 2 | cidade escolhida, desenho do tempo, valores e idade dos dados |
| Vista 3 – Comparação | botão 2 | valores locais e da cidade, com a diferença |
| Muda de cidade | botão 1 | Coimbra, Lisboa, Porto, Londres, Nova Iorque, Tóquio |
| Muda o gráfico | botão 3 | temperatura, humidade ou pressão (últimos ~17 min) |
| Offline | WiFi ou API em baixo | mantém o último valor guardado e indica `OFFLINE` |
| Erro de sensor | 3 leituras inválidas seguidas | mostra `SENSOR!` e `--`, e tenta reiniciar o sensor |

## Parâmetros disponíveis

Definidos no início de `no1_estacao/no1_estacao.ino` (e `segredos.h`):

| Parâmetro | Valor por omissão | Descrição |
|---|---|---|
| `WIFI_SSID`, `WIFI_PASS` | (em `segredos.h`) | rede WiFi de 2.4 GHz |
| `READ_MS` | 10000 | intervalo de leitura do sensor (ms) |
| `API_MS` | 600000 | intervalo de atualização dos dados das cidades (ms) |
| `API_RETRY_MS` | 60000 | espera antes de repetir um pedido que falhou (ms) |
| `WIFI_RETRY_MS` | 10000 | espera entre tentativas de reconectar ao WiFi (ms) |
| `AVG_N` | 5 | amostras da média móvel |
| `HIST_N` | 100 | pontos do histórico do gráfico |
| `TAB_TYPE` | `INITR_BLACKTAB` | variante do ST7735 (se as cores ficarem erradas, usar `INITR_GREENTAB` ou `INITR_REDTAB`) |
| `nomeCidade`, `latCidade`, `lonCidade` | 6 cidades | lista de cidades (nome e coordenadas) |

## Testes

| Teste | Resultado |
|---|---|
| Scanner I2C (`testes/i2c_scanner`) | encontrados AHT20 (0x38) e BMP280 (0x77) |
| Teste do ecrã (`testes/ecra_st7735`) | cores e texto corretos |
| Leitura do sensor a cada 10 s | valores a variar no ecrã e no Monitor Série |
| Comparação com termómetro de referência (erro ≤ 2 °C) | por fazer |
| 3 cidades via API, atualizadas a cada 10 min | por fazer |
| Atraso Nó 1 → Nó 2 (< 5 s) | por fazer |
| Teste contínuo de 1 hora | por fazer |

## Notas

- O módulo disponível é AHT20 + BMP280, e não um BME280 (muda as bibliotecas e os endereços I2C).
- O ESP32-C6 tem numeração de pinos diferente do ESP32 clássico, por isso os pinos do SPI são indicados explicitamente no código (`SPI.begin(18, -1, 23, TFT_CS)`).
- A API usa HTTPS sem validar o certificado (`setInsecure`), por serem dados públicos.
- A pressão das cidades vem do campo `surface_pressure` da Open-Meteo, comparável com a pressão medida no local.
- Alterações ao plano: retirada a caixa/maquete e o OLED; os desenhos do tempo estão no TFT.

## Como contribuir

- A branch `main` guarda a versão estável. O trabalho novo faz-se numa branch própria (por exemplo `feature/espnow`) e entra na `main` por **pull request**.
- Commits pequenos, com uma mensagem a dizer o que mudou (por exemplo `Adiciona vista de comparação local vs cidade`).
- Só entra no repositório código e documentação do projeto. Passwords e ficheiros temporários ficam de fora.

## Licença

Projeto académico (Projeto I, 2026/2027), para uso educativo.
