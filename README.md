# Free Fire Bot - Linux

A Python-based Free Fire game bot named "linux".

## Opzioni di Deployment Gratuite

### 1. GitHub Actions (Soluzione gratuita eccellente)
1. Crea un repository su GitHub con il tuo codice
2. Il file `.github/workflows/bot.yml` eseguirà il bot ogni 6 ore
3. Nessun costo ed è completamente automatizzato

### 2. Railway (Piano gratuito generoso)
1. Registrati su [railway.app](https://railway.app/)
2. Collega il tuo repository GitHub
3. Configura come Background Worker con il file `railway.json`

### 3. Koyeb (Piano gratuito)
1. Registrati su [koyeb.com](https://www.koyeb.com/)
2. Collega il tuo repository GitHub
3. Usa il file `koyeb.yaml` per la configurazione

### 4. Render (Piano gratuito con limitazioni)
1. Registrati su [Render](https://render.com/)
2. Forka questa repository
3. Crea un "Background Worker" con:
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `python Nm.py`

### 5. Fly.io (Piano gratuito)
1. Registrati su [fly.io](https://fly.io/)
2. Installa il CLI di Fly
3. Usa il file `fly.toml` per la configurazione

### 6. Alwaysdata (Piano gratuito)
1. Registrati su [alwaysdata.com](https://www.alwaysdata.com/)
2. Crea un account gratuito
3. Carica i tuoi file tramite FTP
4. Configura un cron job per eseguire il bot

### 7. Termux su Android
1. Installa Termux dall'app store
2. Esegui:
```bash
pkg install python
pip install -r requirements.txt
python Nm.py
```

### 8. Hosting su un tuo computer
```bash
pip install -r requirements.txt
python Nm.py
```

### 9. Utilizzo di un Raspberry Pi
1. Installa Python sul Raspberry Pi
2. Copia i file del bot
3. Esegui `pip install -r requirements.txt`
4. Avvia il bot con `python Nm.py`

## Local Development

To run the bot locally:

```bash
pip install -r requirements.txt
python Nm.py
```

To run the web interface (for status checking):

```bash
python app.py
```

## Testing Pb2 Modules

To test if all protobuf modules are correctly imported:

```bash
python simple_test.py
```

## Project Structure

- `Nm.py` - Main bot implementation (the actual bot that connects to Free Fire)
- `Pb2/` - Protobuf generated Python files
- `.github/workflows/bot.yml` - GitHub Actions workflow
- `railway.json` - Railway configuration
- `koyeb.yaml` - Koyeb configuration
- `fly.toml` - Fly.io configuration
- `api/` - Vercel serverless functions
- `app.py` - Web interface for status checking
- `requirements.txt` - Python dependencies
- `vercel.json` - Vercel configuration
- `render.yaml` - Render configuration (configured as Background Worker)
- `Procfile` - Heroku process configuration
- `runtime.txt` - Python runtime version

## Requirements

- Python 3.9+
- Dependencies listed in `requirements.txt`

## Important Notes

The main bot logic is in `Nm.py` which runs as a continuous process. Many cloud platforms have time limits for free tiers, which may affect the bot's continuous operation.