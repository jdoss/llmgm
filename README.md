# llmgm

Automatically free GPU VRAM for gaming on Linux by unloading LLM models when games start.

Monitors [Feral Interactive's GameMode](https://github.com/FeralInteractive/gamemode) via D-Bus and automatically unloads your LLM backend when gaming begins, then reloads it when you're done.

## Why?

Running local LLMs like Ollama or llama.cpp keeps models loaded in VRAM for fast inference. But when you want to play a game, that VRAM is occupied. This tool automatically:

1. Detects when GameMode activates (game launches)
2. Unloads your LLM model to free VRAM
3. Reloads the model when GameMode deactivates (game exits)

No more manually stopping Ollama before gaming!

## Features

- Supports **Ollama** and **llama.cpp** backends
- Runs as a systemd user service
- Configurable debounce to prevent rapid load/unload cycles
- Simple CLI for manual control
- Zero dependencies beyond Python 3.11+ (uses `uv` for package management)

## Requirements

- Linux with systemd
- [GameMode](https://github.com/FeralInteractive/gamemode) installed and running
- [uv](https://docs.astral.sh/uv/) - Fast Python package manager
- Python 3.11+
- Ollama and/or llama.cpp running as systemd user services

## Important Notes

The systemd unit file for llmgm will be installed in the location where llmgm is downloaded and run from. This means you must:
1. Download llmgm to a location where you have write permissions for systemd user services
2. Run `./llmgm install` from this directory to set up the systemd service

For llama.cpp specifically, we expect it to be running as a systemd user service. The llmgm tool currently doesn't support unloading models from VRAM running llama.cpp via any other method - only systemd service management is supported.

## Installation

### 1. Install uv (if not already installed)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 2. Download the script

```bash
# Clone the repo
git clone https://github.com/jdoss/llmgm.git
cd llmgm

# Or just download the script
curl -LO https://raw.githubusercontent.com/jdoss/llmgm/main/llmgm
chmod +x llmgm
```

### 3. Initialize configuration

```bash
./llmgm init
```

This creates `~/.config/llmgm/config.toml`. Edit it to match your setup:

```toml
[general]
active_backend = "ollama"  # or "llama-cpp"
debounce_seconds = 300     # wait before reloading after gaming

[ollama]
host = "http://localhost:11434"
model = "llama3.2:latest"
keep_alive = "24h"
api_key = ""  # optional, for authenticated servers

[llama-cpp]
host = "http://localhost:8080"
service_name = "llama-cpp.service"  # systemd service to start/stop
```

### 4. Install the systemd service

```bash
./llmgm install
```

### 5. Enable and start the service

```bash
systemctl --user enable --now llmgm.service
```

## Usage

### Check status

```bash
./llmgm status
```

Output:
```
Active Backend: ollama
Config: /home/user/.config/llmgm/config.toml

> Ollama (active)
    Host: http://localhost:11434
    Model: llama3.2:latest
    Status: loaded (llama3.2:latest, 4.2GB VRAM)

  llama.cpp
    Host: http://localhost:8080
    Service: llama-cpp.service
    Status: stopped

  GameMode
    Status: idle
```

### Switch backends

```bash
./llmgm use llama-cpp
```

This will:
1. Unload the current backend (Ollama)
2. Update the config file
3. Load the new backend (llama.cpp)

### Manual load/unload

```bash
# Unload active backend
./llmgm unload

# Load active backend
./llmgm load

# Unload ALL backends
./llmgm unload --all
```

### View service logs

```bash
journalctl --user -u llmgm.service -f
```

## How It Works

1. The monitor connects to D-Bus and subscribes to GameMode property changes
2. When `ClientCount` goes from 0 to 1+ (game started), it **immediately** unloads the active LLM backend
3. When `ClientCount` returns to 0 (game exited), it **waits** for the debounce period before reloading
4. If another game starts during the debounce wait, the reload is cancelled

The debounce only applies to reloading - unloading always happens immediately so your game gets VRAM as fast as possible.

### Backend-specific behavior

**Ollama:**
- Uses the `/api/generate` endpoint with `keep_alive: 0` to unload
- Reloads with configured `keep_alive` duration

**llama.cpp:**
- Stops/starts the systemd user service
- Waits for the server to become healthy before reporting success
- **Note:** This tool currently only supports llama.cpp running as a systemd user service. Direct model unloading without systemd is not supported.

## Environment Variables

All config options can be overridden via environment variables:

| Variable | Description |
|----------|-------------|
| `LLM_GAMEMODE_BACKEND` | Active backend (`ollama` or `llama-cpp`) |
| `LLM_GAMEMODE_DEBOUNCE` | Debounce seconds |
| `OLLAMA_HOST` | Ollama server URL |
| `OLLAMA_MODEL` | Model to load/unload |
| `OLLAMA_KEEP_ALIVE` | Keep alive duration |
| `OLLAMA_API_KEY` | API key for authenticated servers |
| `LLAMA_CPP_HOST` | llama.cpp server URL |
| `LLAMA_CPP_SERVICE` | Systemd service name |

## Troubleshooting

### GameMode not detected

Make sure GameMode is installed and the daemon is running:

```bash
# Install (Fedora)
sudo dnf install gamemode

# Install (Ubuntu/Debian)
sudo apt install gamemode

# Check if running
gamemoded --status
```

### Service fails to start

Check the logs:

```bash
journalctl --user -u llmgm.service -e
```

Common issues:
- `uv` not in PATH - make sure it's installed and accessible
- Config file missing - run `./llmgm init`
- D-Bus connection failed - make sure you're running in a graphical session

### Model takes too long to reload after gaming

The default debounce is 300 seconds (5 minutes) - it waits this long after gaming ends before reloading, in case you start another game. Lower it if you want faster reloads:

```toml
[general]
debounce_seconds = 60  # Wait 1 minute
# debounce_seconds = 0  # Reload immediately (no wait)
```

## Uninstalling

```bash
# Stop and remove the service
./llmgm uninstall

# Optionally remove config
rm -rf ~/.config/llmgm
```

## License

MIT License - see [LICENSE](LICENSE) for details.

## Contributing

Contributions welcome! Please open an issue or PR on GitHub.

## Credits

- [Feral Interactive](https://github.com/FeralInteractive) for GameMode
- [Ollama](https://ollama.ai/) for making local LLMs easy
- [llama.cpp](https://github.com/ggerganov/llama.cpp) for efficient inference
