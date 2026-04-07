# Secure Distribution & "Black-Box" Deployment

I have refactored the bot to support **Secure Distribution**. You can now share your Docker image without exposing your credentials or requiring clients to edit your Python code.

## 1. How it Works (The "Black-Box" Model)
- **Code Isolation**: All your strategy logic sits inside the Docker image.
- **Data Persistence**: We created a new file: `data/user_settings.json`.
- **Plug-and-Play**: When a client starts the container, the bot creates this JSON file. The client then enters their Token/ID via the Dashboard, and it is saved to the JSON file in their local folder—**NOT** in your source code.

---

## 2. Updated Developer Workflow (For You)

### Build & Push the Clean Image
Since we removed your hardcoded credentials from `config.py`, the image is now "Clean" and safe to share:
```bash
docker build -t shivagor/shark-bot-demo:latest .
docker push shivagor/shark-bot-demo:latest
```

---

## 3. Updated Client Workflow (For Your Clients)

Provide your clients with ONLY the `docker-compose.yml` and these instructions:

### Step 1: Launch the Bot
Run the command in your folder:
```bash
docker-compose up -d
```

### Step 2: Configure via Dashboard
1. Open **[http://localhost:8001](http://localhost:8001)**.
2. Click the **Gear (Settings)** icon.
3. Enter your **Dhan Client ID**, **Access Token**, and **Lot Size**.
4. Click **Save All**.

### Step 3: Done!
The bot will validate the credentials and save them to a `data/user_settings.json` file on your computer. Your settings will persist even if you delete the container.

---

> [!IMPORTANT]
> **Source Privacy**: Because we are using Docker, your clients do not need any `.py` files on their machine. They only see the `data/` folder for their own logs and settings.

> [!TIP]
> **Zero-Config Start**: On the very first run, the Dashboard will show "Error: Auth Failed" because the Token is empty. This is expected! The client just needs to use the Settings modal to "Paste & Save" their credentials to get started.
