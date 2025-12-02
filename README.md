
# DOCUMENTO PARA SUBMISSÃO DE PATENTE

---

## DADOS DO DEPOSITANTE

**Nome/Razão Social:** [INSERIR NOME DO DEPOSITANTE]  
**CPF/CNPJ:** [INSERIR CPF OU CNPJ]  
**Endereço:** [INSERIR ENDEREÇO COMPLETO]  
**E-mail:** [INSERIR E-MAIL]  
**Telefone:** [INSERIR TELEFONE]

---

## DADOS DO(S) INVENTOR(ES)

**Nome Completo:** [INSERIR NOME DO INVENTOR]  
**Nacionalidade:** [INSERIR NACIONALIDADE]  
**CPF:** [INSERIR CPF]  
**Endereço:** [INSERIR ENDEREÇO]  
**Qualificação:** [INSERIR QUALIFICAÇÃO PROFISSIONAL]

---

# TÍTULO DA INVENÇÃO

## SISTEMA E DISPOSITIVO EMBARCADO PARA CAPTURA, PROCESSAMENTO E TRANSMISSÃO AUTOMATIZADA DE DADOS AUDIOVISUAIS COM METADADOS AMBIENTAIS VIA ARQUITETURA IoT

---

# 1. CAMPO DA INVENÇÃO

A presente invenção refere-se ao campo de sistemas embarcados para captura de mídia, mais especificamente a um dispositivo de hardware e software integrado capaz de realizar gravações sincronizadas de áudio e vídeo, coletar dados ambientais (temperatura e umidade), gerenciar armazenamento local, e transmitir os dados capturados para infraestrutura em nuvem de forma automatizada e segura.

O sistema encontra aplicação em áreas como monitoramento ambiental, telemedicina, segurança, automação industrial, pesquisa científica e qualquer cenário que demande captura sistemática de dados audiovisuais com metadados contextuais.

---

# 2. FUNDAMENTOS DA INVENÇÃO

## 2.1 Estado da Técnica

Os sistemas convencionais de captura audiovisual apresentam diversas limitações:

1. **Sistemas de CFTV tradicionais:** Limitam-se à captura de vídeo sem integração com sensores ambientais ou metadados contextuais.

2. **Gravadores portáteis:** Requerem intervenção manual para transferência de dados e não possuem conectividade nativa com serviços em nuvem.

3. **Dispositivos IoT existentes:** Geralmente focam em um único tipo de captura (áudio OU vídeo), sem sincronização ou gerenciamento de estado sofisticado.

4. **Sistemas de monitoramento remoto:** Frequentemente dependem de infraestrutura de rede complexa e não oferecem modo de configuração autônomo.

## 2.2 Problemas Técnicos a Serem Resolvidos

- Necessidade de sincronização precisa entre múltiplas fontes de captura (áudio/vídeo)
- Ausência de metadados ambientais contextuais nas gravações
- Dificuldade de configuração de rede em ambientes sem infraestrutura de TI
- Gerenciamento ineficiente de armazenamento em dispositivos embarcados
- Falta de mecanismos de feedback visual para o operador
- Complexidade na integração com serviços de nuvem

---

# 3. SUMÁRIO DA INVENÇÃO

A presente invenção propõe um sistema completo denominado **MARKOO**, composto por:

## 3.1 Componentes de Hardware

- **Unidade de processamento:** Computador embarcado com sistema operacional Linux
- **Módulo de captura de vídeo:** Câmera com suporte a codificação H.264 via hardware
- **Módulo de captura de áudio:** Interface I2S com microfones digitais estéreo
- **Sensor ambiental:** DHT22 para medição de temperatura e umidade
- **Sistema de arrefecimento:** Ventoinha controlada por GPIO
- **Indicadores visuais:** LEDs RGB para sinalização de estados
- **Unidade de armazenamento:** SSD de alta capacidade (980GB)

## 3.2 Componentes de Software

### 3.2.1 Firmware Principal (markoo_firmware)
- API REST para controle remoto via HTTP
- Sistema de estados para gerenciamento de gravação (IDLE, RECORDING, PAUSED)
- Threads paralelas para captura simultânea de áudio e vídeo
- Gerador de metadados JSON com dados da sessão e ambiente
- Cliente para upload para AWS S3 via URLs assinadas

### 3.2.2 Módulo de Configuração WiFi (wifi_selector)
- Modo Access Point para configuração inicial
- Portal web captivo para seleção de rede
- Detecção automática de redes disponíveis

## 3.3 Vantagens e Efeitos Técnicos

1. **Sincronização Nativa:** Captura coordenada de áudio e vídeo com timestamps precisos
2. **Metadados Contextuais:** Inclusão automática de dados ambientais
3. **Operação Autônoma:** Funciona sem necessidade de PC ou smartphone conectado
4. **Configuração Simplificada:** Portal web para configuração WiFi em campo
5. **Escalabilidade:** Arquitetura preparada para múltiplos dispositivos
6. **Segurança:** Autenticação via AWS Cognito e URLs assinadas

---

# 4. DESCRIÇÃO DETALHADA DA INVENÇÃO

## 4.1 Arquitetura do Sistema

O sistema MARKOO opera segundo a seguinte arquitetura:

```
┌─────────────────────────────────────────────────────────────────┐
│                    DISPOSITIVO MARKOO                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │   Câmera    │  │ Microfones  │  │  Sensor     │             │
│  │ (Picamera2) │  │   (I2S)     │  │  DHT22      │             │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘             │
│         │                │                │                     │
│         ▼                ▼                ▼                     │
│  ┌──────────────────────────────────────────────────────┐      │
│  │              RECORD CONTROLLER                        │      │
│  │  ┌────────────────────────────────────────────────┐  │      │
│  │  │           MÁQUINA DE ESTADOS                   │  │      │
│  │  │     IDLE ←──→ RECORDING ←──→ PAUSED           │  │      │
│  │  └────────────────────────────────────────────────┘  │      │
│  └──────────────────────────────────────────────────────┘      │
│                          │                                      │
│         ┌────────────────┼────────────────┐                    │
│         ▼                ▼                ▼                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │   Storage   │  │  AWS Sender │  │  LED Signal │             │
│  │   (SSD)     │  │  (S3/Cognito)│  │  (GPIO)     │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
│                                                                 │
│  ┌──────────────────────────────────────────────────────┐      │
│  │                 API REST (FastAPI)                    │      │
│  │    POST /cmd  │  POST /storage_manager  │  GET /status│      │
│  └──────────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────────┘
                          │
                          ▼
              ┌───────────────────────┐
              │   REDE WiFi / Internet │
              └───────────────────────┘
                          │
                          ▼
              ┌───────────────────────┐
              │    AWS Cloud Services │
              │   (S3 / Cognito / API) │
              └───────────────────────┘
```

## 4.2 Fluxo Operacional

### 4.2.1 Inicialização do Sistema

1. O dispositivo é energizado e executa boot do sistema operacional
2. O serviço systemd `markoo.service` é iniciado automaticamente
3. O firmware inicializa os recursos de hardware:
   - Abertura da câmera via Picamera2
   - Configuração da interface de áudio I2S
   - Inicialização do sensor DHT22
   - Configuração dos pinos GPIO para LEDs e ventoinha
4. Sequência visual de LEDs indica inicialização bem-sucedida
5. Servidor HTTP é disponibilizado na porta 8000

### 4.2.2 Processo de Gravação

O ciclo de gravação segue o seguinte fluxo:

1. **Comando RECORD recebido:**
   - Ventoinha é desligada (redução de ruído)
   - Diretório de armazenamento é criado/verificado
   - Timestamp de início é registrado
   - Threads de captura de áudio e vídeo são iniciadas
   - LED de gravação é aceso
   - Estado muda para RECORDING

2. **Durante a gravação:**
   - Frames de vídeo são capturados continuamente (30 fps)
   - Áudio é amostrado a 48kHz, 16-bit, estéreo
   - Dados são enfileirados para escrita assíncrona
   - Codificação H.264 via aceleração de hardware

3. **Comando PAUSE (opcional):**
   - Captura é suspensa temporariamente
   - Estado muda para PAUSED
   - LED pisca para indicar pausa

4. **Comando STOP:**
   - Eventos de parada são sinalizados
   - Threads aguardam conclusão da escrita
   - Metadados são coletados (ffprobe)
   - Arquivo JSON de metadados é gerado
   - Temperatura e umidade são registradas
   - Ventoinha é religada
   - Estado retorna para IDLE

### 4.2.3 Transmissão para Nuvem

1. Comando SEND é recebido com client_id e session
2. Diretório da sessão é compactado em arquivo ZIP
3. Token de autenticação é obtido via AWS Cognito
4. URL assinada é solicitada à API
5. Arquivo ZIP é enviado via HTTP PUT
6. Após sucesso, arquivo ZIP local é removido

## 4.3 Estrutura de Dados

### 4.3.1 Organização do Armazenamento

```
/media/storage/
├── {client_id}_data_{session_1}/
│   ├── {client_id}_{session_1}_{activity_1}.mp4
│   ├── {client_id}_{session_1}_{activity_1}.wav
│   ├── {client_id}_{session_1}_{activity_1}.json
│   ├── {client_id}_{session_1}_{activity_2}.mp4
│   ├── {client_id}_{session_1}_{activity_2}.wav
│   └── {client_id}_{session_1}_{activity_2}.json
├── {client_id}_data_{session_2}/
│   └── ...
└── ...
```

### 4.3.2 Estrutura do Arquivo de Metadados (JSON)

```json
{
    "client_id": "identificador do cliente",
    "device_id": "identificador único do dispositivo (MAC)",
    "session": "identificador da sessão",
    "activity": "identificador da atividade",
    "temperature": "temperatura ambiente em °C",
    "humidity": "umidade relativa em %",
    "timestamp_start": "YYYY-MM-DD HH:MM:SS",
    "timestamp_end": "YYYY-MM-DD HH:MM:SS",
    "video_metadata": "Duration: HH:MM:SS.ms\nStream: codec info",
    "audio_metadata": "Duration: HH:MM:SS.ms\nStream: codec info",
    "request_metadata": { "dados opcionais enviados pelo cliente" }
}
```

## 4.4 Sistema de Estados

O dispositivo opera em uma máquina de estados com três estados principais:

```
        RECORD            RESUME
    ┌──────────────┐  ┌──────────────┐
    │              │  │              │
    ▼              │  ▼              │
┌──────┐      ┌────────────┐    ┌────────┐
│ IDLE │─────►│ RECORDING  │───►│ PAUSED │
└──────┘      └────────────┘    └────────┘
    ▲              │                 │
    │              │                 │
    └──────────────┴─────────────────┘
           STOP            STOP
```

**Transições válidas:**
- IDLE → RECORDING: Comando RECORD
- RECORDING → PAUSED: Comando PAUSE
- PAUSED → RECORDING: Comando RESUME
- RECORDING → IDLE: Comando STOP
- PAUSED → IDLE: Comando STOP

## 4.5 Interface de Programação (API)

### 4.5.1 Endpoint POST /cmd

Comandos de controle de gravação.

**Payload de requisição:**
```json
{
    "cmd": "RECORD|RESUME|PAUSE|STOP|SEND",
    "client_id": "string",
    "session": "string",
    "activity": "string",
    "json_data": { } // opcional, apenas para STOP
}
```

### 4.5.2 Endpoint POST /storage_manager

Comandos de gerenciamento de armazenamento.

**Comandos disponíveis:**
- LIST_ALL: Lista todos os diretórios
- LIST_SESSION: Lista sessões de um cliente
- LIST_ACTIVITYS: Lista atividades de uma sessão
- FULL_CLEANUP: Remove todos os arquivos
- DELETE_SESSION: Remove sessão específica
- DELETE_ACTIVITY: Remove atividade específica
- STORAGE_USAGE: Exibe uso do disco

### 4.5.3 Endpoint GET /status

Retorna o estado atual do dispositivo: "IDLE", "RECORDING" ou "PAUSED".

## 4.6 Sistema de Sinalização Visual (LEDs)

O sistema utiliza três LEDs para feedback visual:

| LED | Função | Padrões |
|-----|--------|---------|
| Gravação | Indica estado de captura | Aceso: gravando, Piscando: pausado, Apagado: idle |
| Erro | Indica falhas de hardware | Padrões específicos para câmera/microfone |
| Rede | Indica transmissão de dados | Aceso: enviando, Piscando: erro de transmissão |

**Sequência de inicialização:** Os três LEDs acendem em sequência (erro → gravação → rede) indicando que todos os subsistemas foram inicializados corretamente.

## 4.7 Módulo de Configuração WiFi (AP Mode)

Quando o dispositivo não consegue conectar-se a uma rede WiFi conhecida:

1. Interface virtual `wlan1` é criada em modo Access Point
2. Serviços `hostapd` e `dnsmasq` são ativados
3. Rede "Polo_config" é disponibilizada (senha: 12345678)
4. Servidor web é iniciado em `192.168.1.1:8080`
5. Portal exibe redes disponíveis para seleção
6. Usuário seleciona rede e insere credenciais
7. Dispositivo tenta conexão e exibe resultado

---

# 5. REIVINDICAÇÕES

## 5.1 Reivindicação Independente Principal

1. **SISTEMA EMBARCADO PARA CAPTURA E TRANSMISSÃO DE DADOS AUDIOVISUAIS COM METADADOS AMBIENTAIS**, caracterizado por compreender:
   
   a) Uma unidade de processamento embarcado executando sistema operacional Linux;
   
   b) Um módulo de captura de vídeo com câmera digital e codificação H.264 por hardware;
   
   c) Um módulo de captura de áudio via interface I2S com microfones digitais;
   
   d) Um sensor de temperatura e umidade para coleta de dados ambientais;
   
   e) Uma unidade de armazenamento local de alta capacidade;
   
   f) Um controlador de gravação implementando máquina de estados com transições controladas;
   
   g) Uma interface de programação REST para controle remoto via rede;
   
   h) Um módulo de transmissão para upload seguro para serviços de nuvem;
   
   i) Um sistema de indicação visual por LEDs para feedback do operador;
   
   j) Um módulo de configuração de rede via portal web em modo Access Point.

## 5.2 Reivindicações Dependentes

2. Sistema de acordo com a reivindicação 1, caracterizado pelo fato de que o controlador de gravação opera em três estados distintos (IDLE, RECORDING, PAUSED) com transições determinísticas controladas por comandos via API.

3. Sistema de acordo com a reivindicação 1, caracterizado pelo fato de que a captura de áudio e vídeo ocorre em threads paralelas com sincronização via eventos compartilhados.

4. Sistema de acordo com a reivindicação 1, caracterizado pelo fato de que os metadados gerados incluem automaticamente dados ambientais de temperatura e umidade coletados no momento do encerramento da gravação.

5. Sistema de acordo com a reivindicação 1, caracterizado pelo fato de que o módulo de transmissão utiliza autenticação via AWS Cognito e URLs assinadas para upload seguro para Amazon S3.

6. Sistema de acordo com a reivindicação 1, caracterizado pelo fato de que o sistema de ventilação é automaticamente desligado durante gravações para redução de ruído ambiente.

7. Sistema de acordo com a reivindicação 1, caracterizado pelo fato de que o módulo de configuração WiFi cria automaticamente uma rede Access Point quando não há conectividade disponível.

8. Sistema de acordo com a reivindicação 1, caracterizado pelo fato de que os LEDs indicadores apresentam padrões distintos de piscamento para diferentes tipos de erro (câmera, microfone, transmissão).

9. Sistema de acordo com a reivindicação 1, caracterizado pelo fato de que a organização de armazenamento segue hierarquia cliente/sessão/atividade para gestão eficiente dos dados.

10. Sistema de acordo com a reivindicação 1, caracterizado pelo fato de que a API REST expõe endpoints separados para controle de gravação (/cmd), gerenciamento de armazenamento (/storage_manager) e consulta de status (/status).

---

# 6. RESUMO

A presente invenção refere-se a um **SISTEMA E DISPOSITIVO EMBARCADO PARA CAPTURA, PROCESSAMENTO E TRANSMISSÃO AUTOMATIZADA DE DADOS AUDIOVISUAIS COM METADADOS AMBIENTAIS VIA ARQUITETURA IoT**, denominado MARKOO.

O sistema compreende uma unidade de processamento embarcado com módulos integrados de captura de vídeo (câmera digital com codificação H.264 por hardware), captura de áudio (interface I2S com microfones digitais estéreo), sensor ambiental (DHT22 para temperatura e umidade), armazenamento local em SSD de alta capacidade, e conectividade WiFi.

O firmware implementa uma máquina de estados (IDLE/RECORDING/PAUSED) para controle preciso do processo de gravação, com captura paralela e sincronizada de áudio e vídeo em threads dedicadas. Ao término de cada gravação, metadados são automaticamente gerados incluindo timestamps, dados ambientais, informações técnicas dos arquivos e metadados customizados do cliente.

A transmissão para nuvem é realizada via integração nativa com AWS, utilizando autenticação Cognito e upload para S3 via URLs assinadas. O sistema inclui ainda um módulo de configuração WiFi via portal web em modo Access Point, permitindo configuração em campo sem necessidade de ferramentas especializadas.

Indicadores visuais por LED fornecem feedback imediato do estado operacional, incluindo padrões específicos para diferentes condições de erro. A arquitetura modular e a API REST documentada permitem integração com sistemas externos e escalabilidade para múltiplos dispositivos.

**Palavras-chave:** Sistema embarcado, IoT, captura audiovisual, metadados ambientais, AWS, máquina de estados, API REST.

---

# 7. DESENHOS E FIGURAS

## Figura 1 - Arquitetura Geral do Sistema
[Referência: ./asserts/Arch.png]

## Figura 2 - Diagrama de Transição de Estados
[Referência: ./asserts/state_flow.jpeg]

## Figura 3 - Arquitetura de Armazenamento
[Referência: ./asserts/data_save_arch.png]

## Figura 4 - Tela de Sucesso da Configuração WiFi
[Referência: ./asserts/sucess.png]

## Figura 5 - Tela de Erro da Configuração WiFi
[Referência: ./asserts/error.png]

---

# ANEXOS - LISTAGEM COMPLETA DO CÓDIGO-FONTE

Os anexos contendo a listagem completa do código-fonte estão disponíveis nos seguintes arquivos:

- **ANEXO_A_FIRMWARE_PRINCIPAL.md** - Código do firmware principal (main.py e serviços)
- **ANEXO_B_DISPOSITIVOS.md** - Código dos módulos de dispositivos (Audio, Video, Sensores)
- **ANEXO_C_WIFI_SELECTOR.md** - Código do módulo de configuração WiFi
- **ANEXO_D_CONFIGURACOES.md** - Arquivos de configuração e serviços do sistema

---

*Documento gerado em: [DATA]*
*Versão: 1.0*

