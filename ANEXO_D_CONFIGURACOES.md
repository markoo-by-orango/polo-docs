# ANEXO D - ARQUIVOS DE CONFIGURAÇÃO E SERVIÇOS DO SISTEMA

Este anexo contém a listagem completa dos arquivos de configuração do sistema MARKOO.

---

## D.1 - Serviço Systemd Principal (markoo.service)

**Localização:** `markoo_firmware/markoo.service`

**Descrição:** Este arquivo define o serviço systemd que gerencia a execução automática do firmware MARKOO durante a inicialização do sistema operacional. O serviço é configurado para reiniciar automaticamente em caso de falha.

```ini
[Unit]
Description=Markoo Service
After=network.target

[Service]
Type=simple
User=markoo
WorkingDirectory=/home/markoo/markoo_env/
ExecStart=/home/markoo/markoo_env/bin/python /home/markoo/markoo_env/markoo_firmware/main.py
Environment="PATH=/home/markoo/markoo_env/bin:/usr/bin:/bin"
Environment="VIRTUAL_ENV=/home/markoo/markoo_env"
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### Explicação dos Parâmetros:

| Parâmetro | Descrição |
|-----------|-----------|
| `Description` | Nome descritivo do serviço |
| `After=network.target` | Garante que o serviço inicia após a rede estar disponível |
| `Type=simple` | Tipo de serviço - processo principal permanece em foreground |
| `User=markoo` | Usuário do sistema sob o qual o serviço executa |
| `WorkingDirectory` | Diretório de trabalho do ambiente virtual Python |
| `ExecStart` | Comando para iniciar o serviço |
| `Environment` | Variáveis de ambiente necessárias |
| `Restart=always` | Reinicia automaticamente em caso de falha |
| `RestartSec=10` | Aguarda 10 segundos antes de reiniciar |
| `WantedBy=multi-user.target` | Inicia no nível de execução multi-usuário |

---

## D.2 - Configuração de Áudio ALSA (asound.conf)

**Localização:** `asound.conf` (raiz do projeto, deve ser copiado para `/etc/asound.conf`)

**Descrição:** Este arquivo configura o subsistema de áudio ALSA para utilizar os microfones I2S (Google Voice Bonnet ou similar). Define o dispositivo de hardware e controle de volume por software.

```conf
#This section makes a reference to your I2S hardware, adjust the card name
# to what is shown in arecord -l after card x: before the name in []
#You may have to adjust channel count also but stick with default first
pcm.dmic_hw {
	type hw
	card sndrpigooglevoi
	channels 2
	format S32_LE
}

#This is the software volume control, it links to the hardware above and after
# saving the .asoundrc file you can type alsamixer, press F6 to select
# your I2S mic then F4 to set the recording volume and arrow up and down
# to adjust the volume
# After adjusting the volume - go for 50 percent at first, you can do
# something like 
# arecord -D dmic_sv -c2 -r 48000 -f S32_LE -t wav -V mono -v myfile.wav
pcm.dmic_sv {
	type softvol
	slave.pcm dmic_hw
	control {
		name "Boost Capture Volume"
		card sndrpigooglevoi
	}
	min_dB -3.0
	max_dB 30.0
}
```

### Explicação dos Parâmetros:

| Seção | Parâmetro | Descrição |
|-------|-----------|-----------|
| `pcm.dmic_hw` | `type hw` | Tipo de dispositivo - hardware direto |
| `pcm.dmic_hw` | `card sndrpigooglevoi` | Nome da placa de som (I2S) |
| `pcm.dmic_hw` | `channels 2` | Número de canais (estéreo) |
| `pcm.dmic_hw` | `format S32_LE` | Formato de áudio (32-bit signed, little-endian) |
| `pcm.dmic_sv` | `type softvol` | Controle de volume por software |
| `pcm.dmic_sv` | `slave.pcm dmic_hw` | Vincula ao dispositivo de hardware |
| `pcm.dmic_sv` | `min_dB -3.0` | Ganho mínimo (-3 dB) |
| `pcm.dmic_sv` | `max_dB 30.0` | Ganho máximo (+30 dB) |

---

## D.3 - Dependências do Sistema (requirements.txt)

**Localização:** `markoo_firmware/requirements.txt`

**Descrição:** Lista de dependências Python necessárias para executar o firmware MARKOO. Todas as versões são fixadas para garantir reprodutibilidade.

```
fastapi==0.111.1
gpiod==2.1.3
netifaces==0.11.0
boto3==1.35.50
uvicorn==0.17.6
requests==2.32.3
PyAudio==0.2.14
adafruit-circuitpython-dht==4.0.5
```

### Descrição das Dependências:

| Pacote | Versão | Finalidade |
|--------|--------|------------|
| `fastapi` | 0.111.1 | Framework web para API REST |
| `gpiod` | 2.1.3 | Interface Python para GPIO Linux |
| `netifaces` | 0.11.0 | Acesso a interfaces de rede |
| `boto3` | 1.35.50 | SDK AWS para Python |
| `uvicorn` | 0.17.6 | Servidor ASGI para FastAPI |
| `requests` | 2.32.3 | Cliente HTTP |
| `PyAudio` | 0.2.14 | Interface Python para PortAudio |
| `adafruit-circuitpython-dht` | 4.0.5 | Driver para sensor DHT22 |

---

## D.4 - Variáveis de Ambiente Necessárias

**Descrição:** O sistema MARKOO requer as seguintes variáveis de ambiente configuradas em um arquivo `.env` ou no ambiente do sistema.

```env
# Configuração de Pinos GPIO
FAN_GPIO_PIN=<número do pino GPIO para ventoinha>
RECORDING_PIN=<número do pino GPIO para LED de gravação>
ERROR_PIN=<número do pino GPIO para LED de erro>
NETWORK_PIN=<número do pino GPIO para LED de rede>

# Configuração de Armazenamento
MEDIA_PATH=<caminho para o diretório de mídia, ex: /media/storage>

# Credenciais AWS
AWS_MARKOO_CLIENT_ID=<ID do cliente Cognito>
AWS_MARKOO_USER_POOL_ID=<ID do User Pool Cognito>
AWS_MARKOO_USER=<nome de usuário Cognito>
AWS_MARKOO_PASSWORD=<senha do usuário Cognito>
AWS_API_URL=<URL da API para obtenção de URLs assinadas>
```

### Descrição das Variáveis:

| Variável | Tipo | Descrição |
|----------|------|-----------|
| `FAN_GPIO_PIN` | Integer | Pino GPIO conectado ao controle da ventoinha |
| `RECORDING_PIN` | Integer | Pino GPIO conectado ao LED indicador de gravação |
| `ERROR_PIN` | Integer | Pino GPIO conectado ao LED indicador de erro |
| `NETWORK_PIN` | Integer | Pino GPIO conectado ao LED indicador de rede |
| `MEDIA_PATH` | String | Caminho absoluto para o diretório de armazenamento |
| `AWS_MARKOO_CLIENT_ID` | String | Client ID da aplicação no AWS Cognito |
| `AWS_MARKOO_USER_POOL_ID` | String | ID do User Pool no AWS Cognito |
| `AWS_MARKOO_USER` | String | Usuário para autenticação AWS |
| `AWS_MARKOO_PASSWORD` | String | Senha para autenticação AWS |
| `AWS_API_URL` | String | Endpoint da API para obter URLs assinadas S3 |

---

## D.5 - Estrutura de Diretórios do Projeto

```
polo-api/
├── README.md                          # Documentação principal
├── asound.conf                        # Configuração ALSA
├── data_save_arch.drawio              # Diagrama de arquitetura
│
├── asserts/                           # Recursos visuais
│   ├── Arch.png                       # Diagrama de arquitetura
│   ├── data_save_arch.png             # Diagrama de armazenamento
│   ├── error.png                      # Screenshot de erro WiFi
│   ├── state_flow.jpeg                # Diagrama de estados
│   └── sucess.png                     # Screenshot de sucesso WiFi
│
├── markoo_firmware/                   # Firmware principal
│   ├── main.py                        # Ponto de entrada
│   ├── markoo.service                 # Serviço systemd
│   ├── requirements.txt               # Dependências Python
│   │
│   ├── devices/                       # Módulos de hardware
│   │   ├── Audio.py                   # Captura de áudio
│   │   ├── DHT_sensor.py              # Sensor de temperatura/umidade
│   │   ├── Fan.py                     # Controle de ventoinha
│   │   └── Video.py                   # Captura de vídeo
│   │
│   ├── logs/                          # Diretório de logs
│   │   └── app.log                    # Log da aplicação
│   │
│   ├── services/                      # Serviços de negócio
│   │   ├── API_Services.py            # Handlers da API
│   │   ├── AWS_Sender.py              # Cliente AWS
│   │   ├── LedsSignal.py              # Controle de LEDs
│   │   ├── RecordController.py        # Controlador de gravação
│   │   └── Storage.py                 # Gerenciamento de armazenamento
│   │
│   └── utils/                         # Utilitários
│       └── utils.py                   # Funções auxiliares e enums
│
└── wifi_selector/                     # Módulo de configuração WiFi
    ├── config.py                      # Servidor web FastAPI
    ├── wifi_sel.service               # Serviço systemd
    ├── wifi_sel.sh                    # Script de inicialização
    │
    ├── static/                        # Arquivos estáticos
    │   └── css/
    │       └── styles.css             # Estilos CSS
    │
    └── templates/                     # Templates HTML
        ├── connecting.html            # Página de conexão
        ├── error.html                 # Página de erro
        ├── form.html                  # Formulário principal
        └── sucess.html                # Página de sucesso
```

---

## D.6 - Instruções de Instalação

### D.6.1 - Requisitos de Hardware

- Raspberry Pi 4 ou superior (recomendado: 4GB RAM)
- Câmera compatível com Picamera2 (Pi Camera Module v2 ou v3)
- Placa de microfones I2S (Google Voice Bonnet ou equivalente)
- Sensor DHT22 conectado ao GPIO
- SSD externo via USB 3.0 (recomendado: 980GB)
- LEDs indicadores (3x) com resistores apropriados
- Ventoinha de resfriamento com controle GPIO

### D.6.2 - Instalação do Sistema

```bash
# 1. Criar ambiente virtual
python3 -m venv /home/markoo/markoo_env

# 2. Ativar ambiente virtual
source /home/markoo/markoo_env/bin/activate

# 3. Instalar dependências
pip install -r requirements.txt

# 4. Copiar configuração de áudio
sudo cp asound.conf /etc/asound.conf

# 5. Instalar serviços systemd
sudo cp markoo_firmware/markoo.service /etc/systemd/system/
sudo cp wifi_selector/wifi_sel.service /etc/systemd/system/

# 6. Habilitar serviços
sudo systemctl enable markoo.service
sudo systemctl enable wifi_sel.service

# 7. Iniciar serviços
sudo systemctl start markoo.service
```

### D.6.3 - Configuração de Permissões GPIO

```bash
# Adicionar usuário ao grupo gpio
sudo usermod -aG gpio markoo

# Configurar regras udev para acesso ao GPIO
echo 'SUBSYSTEM=="gpio", KERNEL=="gpiochip*", GROUP="gpio", MODE="0660"' | \
    sudo tee /etc/udev/rules.d/99-gpio.rules

# Recarregar regras
sudo udevadm control --reload-rules
```

---

*Fim do Anexo D*

---

# DECLARAÇÃO DE AUTENTICIDADE

Declaro que o código-fonte apresentado neste documento e seus anexos é original e foi desenvolvido pelo(s) inventor(es) listado(s) no documento principal de patente.

Todo o código é propriedade intelectual do depositante e está sendo submetido como parte integrante do pedido de patente do **SISTEMA E DISPOSITIVO EMBARCADO PARA CAPTURA, PROCESSAMENTO E TRANSMISSÃO AUTOMATIZADA DE DADOS AUDIOVISUAIS COM METADADOS AMBIENTAIS VIA ARQUITETURA IoT (MARKOO)**.

---

*Fim dos Anexos*

