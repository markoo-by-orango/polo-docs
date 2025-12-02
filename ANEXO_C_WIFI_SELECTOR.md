# ANEXO C - CÓDIGO-FONTE DO MÓDULO DE CONFIGURAÇÃO WIFI

Este anexo contém a listagem completa do código-fonte do módulo de configuração WiFi (AP Mode) do sistema MARKOO.

---

## C.1 - Servidor Web de Configuração (config.py)

**Localização:** `wifi_selector/config.py`

```python
from fastapi import FastAPI, Request, Form, HTTPException
from fastapi.responses import HTMLResponse
from fastapi.templating import Jinja2Templates
from fastapi.staticfiles import StaticFiles

import subprocess

app = FastAPI()
app.mount("/static", StaticFiles(directory="static"), name="static")

templates = Jinja2Templates(directory="templates")

@app.get('/', response_class=HTMLResponse)
async def index(request: Request):
    list_redes = get_ssid()
    redes = remove_duplicates(list_redes)
    print(redes)
    return templates.TemplateResponse("form.html", {"request": request, "redes": redes})


@app.post('/submit', response_class=HTMLResponse)
async def submit(request: Request, ssid: str = Form(...), senha: str = Form(...)):
    try:
        cmd = ["nmcli", "d", "wifi", "connect", ssid, "password", senha]
        result = subprocess.run(cmd, check=True, capture_output=True, text=True)
        #return f"Command executed successfully: {result.stdout}"
        return templates.TemplateResponse("connecting.html", {"request": request}, status_code=200)
    except subprocess.CalledProcessError as e:
        raise HTTPException(status_code=500, detail=f"Error executing command: {e}")


@app.get('/check-connection', response_class=HTMLResponse)
async def check_network(request: Request):
    cmd = f"nmcli -t -f ACTIVE dev wifi | grep '^yes'"
    state = subprocess.run(cmd, shell=True, check=True, capture_output=True, text=True)
    if state.stdout.strip() == "yes":
        return templates.TemplateResponse("sucess.html", {"request": request}, status_code=200)
    else:
        return templates.TemplateResponse("error.html", {"request": request}, status_code=200)



def get_ssid():
    cmd = 'nmcli -f SSID,SIGNAL device wifi list'
    out = subprocess.run(cmd, shell=True, check=True, capture_output=True, text=True)
    wifi_list = []
    lines = out.stdout.splitlines()
    for line in lines[1:]:  # Skip the header line
        fields = line.split()
        if len(fields) >= 2 and fields[-1] != 'SIGNAL':
            signal = fields[-1]
            if signal.isdigit() and int(signal) >= 80:
                ssid = ' '.join(fields[:-1])
                wifi_list.append(ssid)
        elif len(fields) == 1 and fields[-1] != 'SIGNAL':
            wifi_list.append(fields[0])
    
    return wifi_list

def remove_duplicates(x):
    return list(dict.fromkeys(x))

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="192.168.1.1", port=8080)
```

---

## C.2 - Script de Inicialização do AP Mode (wifi_sel.sh)

**Localização:** `wifi_selector/wifi_sel.sh`

```bash
#!/bin/bash


log() {
    echo "[+] - $(date +'%Y-%m-%d %H:%M:%S') $1"
}


Check for an active internet connection
if ping -q -c 1 -W 1 8.8.8.8 >/dev/null; then
    log "Internet is available, exiting setup mode."
    sleep 5
    exit 0
else
    log "No internet connection. Starting Wi-Fi setup."
    
    # Add virtual interface
    log "Creating virtual interface." 
    sudo iw dev wlan0 interface add wlan1 type __ap

    log "Make wlan1 no managed to prevent be removed by NetoworkManager."
    # I dont know why but i need to do this to prevent the system to remove the virtual interface
    sudo nmcli device set wlan1 managed no


    log "Add a fixed IP address to wlan1: 192.168.1.1/24"
    # Add static ip to virtual interface
    sudo ip addr add 192.168.1.1/24 dev wlan1

    # Enable AP Mode
    sleep 2
    log "Restarting hostapd."
    sudo systemctl restart hostapd
    sleep 2
    log "Restarting dnsmasq."
    sudo systemctl restart dnsmasq
    sleep 2

    # Start FastAPI server
    log "Bring up portal application"
    sudo python config.py
fi
```

---

## C.3 - Serviço Systemd (wifi_sel.service)

**Localização:** `wifi_selector/wifi_sel.service`

```ini
[Unit]

Description=Wi-Fi Selector Service
After=network-online.target

[Service]
Type=simple
User=root
ExecStart=/home/markoo/wifi_selector/wifi_sel.sh
WorkingDirectory=/home/markoo/wifi_selector
StandardOutput=journal
StandardError=journal
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

---

## C.4 - Templates HTML

### C.4.1 - Formulário Principal (form.html)

**Localização:** `wifi_selector/templates/form.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wifi Selector</title>
    <link rel="stylesheet" href="{{ url_for('static', path='/css/styles.css') }}">
</head>
<body>
    <div class="container">
        <h2>Markoo Wifi Selector</h2>
        <form action="/submit" method="post">
            <div class="form-group">
                <label for="ssid">SELECIONE A REDE WI-FI:</label>
                <select id="ssid" name="ssid">
                    {% for rede in redes %}
                    <option value="{{ rede }}">{{ rede }}</option>
                    {% endfor %}
                </select>
            </div>
            <div class="form-group">
                <label for="senha">SENHA:</label>
                <input type="password" id="senha" name="senha">
            </div>
            <button type="submit">Enviar</button>
        </form>
    </div>
</body>
</html>
```

### C.4.2 - Página de Conexão (connecting.html)

**Localização:** `wifi_selector/templates/connecting.html`

```html
<!DOCTYPE HTML><html>
<head>
  <title>Connecting to WiFi</title>
  <meta http-equiv="refresh" content="10;url=/check-connection">
  <style>
    body {
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      background-color: #f0f0f0;
    }
    .container {
      text-align: center;
    }
  </style>
</head>
<body>
  <div class="container">
    <h2>Connecting to WiFi...</h2>
    <p>Please wait while we connect to the WiFi network.</p>
  </div>
</body>
</html>
```

### C.4.3 - Página de Sucesso (sucess.html)

**Localização:** `wifi_selector/templates/sucess.html`

```html
<!DOCTYPE HTML>
<html>

<head>
    <title>WiFi Connection Success</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background-color: #f0f0f0;
            color: #155724;
        }

        .container {
            background-color: #d4edda;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            border: 1px solid #c3e6cb;
            text-align: center;

            margin-bottom: 5%;
        }

        h2 {
            color: #155724;
        }

        button {
            background-color: #4CAF50;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 20px;
        }

        select {
            width: 80%;
            background-color: #fff;
            color: #333;
            padding: 10px 20px;
            margin-top: 0;
            cursor: pointer;
            border-radius: 5px;
        }

        button:hover {
            background-color: #45a049;
        }
    </style>
</head>

<body onload="fetchPatients()">
    <div class="organization">
        <div class="container">
            <h2>WiFi Connection Successful</h2>
            <p>The Devie has successfully connected to the WiFi network.</p>
            <button onclick="window.location.href='/'">Back</button>
        </div>
    </div>
</body>

</html>
```

### C.4.4 - Página de Erro (error.html)

**Localização:** `wifi_selector/templates/error.html`

```html
<!DOCTYPE HTML><html>
<head>
  <title>WiFi Connection Failed</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      background-color: #f0f0f0;
      color: #721c24;
    }
    .container {
      background-color: #f8d7da;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
      border: 1px solid #f5c6cb;
      text-align: center;
    }
    h2 {
      color: #721c24;
    }
    button {
      background-color: #d9534f;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      margin-top: 20px;
    }
    button:hover {
      background-color: #c9302c;
    }
  </style>
</head>
<body>
  <div class="container">
    <h2>WiFi Connection Failed</h2>
    <p>Failed to connect to the WiFi network. Please check your credentials and try again.</p>
    <button onclick="window.location.href='/'">Back</button>
  </div>
</body>
</html>
```

---

## C.5 - Estilos CSS (styles.css)

**Localização:** `wifi_selector/static/css/styles.css`

```css
/* styles.css - Estilos básicos para substituir Bootstrap */
body {
    font-family: Arial, sans-serif;
    background-color: #f8f9fa;
    margin: 0;
    padding: 0;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

.container {
    width: 100%;
    max-width: 400px;
    background: white;
    padding: 20px;
    border-radius: 8px;
    box-shadow: 0px 4px 6px rgba(0, 0, 0, 0.1);
}

h2 {
    text-align: center;
    margin-bottom: 20px;
}

.form-group {
    margin-bottom: 15px;
}

label {
    font-weight: bold;
    display: block;
    margin-bottom: 5px;
}

select, input {
    width: 100%;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 5px;
    font-size: 16px;
}

button {
    width: 100%;
    padding: 10px;
    background-color: #007bff;
    color: white;
    border: none;
    border-radius: 5px;
    font-size: 16px;
    cursor: pointer;
    margin-top: 10px;
}

button:hover {
    background-color: #0056b3;
}
```

---

*Fim do Anexo C*

