# ComfyUI Ox Manager

![ComfyUI Ox Manager main window: installation page with the latest recommended runtime and the live terminal](docs/screenshot.png)

🇬🇧 [English](#-english) | 🇷🇺 [Русский](#-русский)

---

### 🇬🇧 English

**ComfyUI Ox Manager** is a portable Windows launcher that installs, configures, launches and maintains [ComfyUI](https://github.com/Comfy-Org/ComfyUI) — one `.exe` file, no command line needed.

#### ✨ Features

- 📦 **One-click installation** — install ComfyUI by preset ("ComfyUI last") or manually, choosing Python, CUDA and PyTorch versions yourself.
- 🧠 **"Latest for ComfyUI"** — the manager checks the official PyTorch index and PyPI and shows the newest Python + CUDA + Torch combination that actually works with ComfyUI on your PC (driver, GPU and package-wheel availability are verified, not just version numbers).
- 🛡️ **Torch protection** — installed CUDA torch/torchvision/torchaudio and your Python environment are never replaced by node or package dependencies (on by default, can be switched off).
- 🎮 **GPU-aware CUDA rules** — incompatible CUDA builds (no kernels for your GPU) are blocked, and versions below the ComfyUI-recommended cu130+ are clearly marked.
- 🧩 **Nodes page** — install custom nodes from a curated database, favorite sets and your own GitHub repositories; check for node updates.
- 📚 **Packages page** — install additional Python packages with one click, with the same torch protection.
- ▶️ **Launch / Stop / Restart** — multiple named launch presets (port, VRAM mode, CLI flags); ComfyUI opens in your browser automatically.
- 🔄 **Updates** — update ComfyUI itself, nodes and packages in a few clicks.
- 🗂️ **Folders** — keep several independent ComfyUI installations and switch between them.
- 💾 **Backup** — save and restore the whole runtime environment.
- 📝 **Workflows** — browse your workflows and see which nodes each of them needs.
- 📊 **Live monitoring** — CPU, GPU temperature and VRAM, RAM, network, installed Python/PyTorch/CUDA versions; one-click RAM and GPU memory cleanup.
- 🧾 **Live terminal** — the full ComfyUI log right in the window.
- 🌍 **Interface** — English / Russian, dark theme, the manager itself needs no installation.

#### 💻 Requirements

- Windows 10/11 x64
- NVIDIA GPU with a recent driver (CPU-only mode also supported)
- Internet connection for the first installation (ComfyUI, Python and packages are downloaded)

#### 📂 Getting started

1. **Create a folder** and place two files in it: `comfyui-ox-manager.exe` and, if you have one, the config file (`ComfyUI-OX-Manager-Settings.json`). Everything — ComfyUI, Python and models — is installed next to the `.exe`.
2. **Run** `comfyui-ox-manager.exe`.
3. **Install ComfyUI**: open the *Installation* page and press **↓ Install** (preset "ComfyUI last"). Or use *Manual installation*: press **↓ Apply** next to the *"Latest for ComfyUI"* line, then **↓ Install / Reinstall**. Wait until the installation finishes in the terminal on the right.
4. **Install packages and nodes**: open the *Packages* and *Nodes* pages, select what you need and install it. Keep the **"Keep Torch, CUDA and Python"** checkbox enabled so nothing breaks your CUDA environment.
5. **Launch ComfyUI**: press **▷ Launch** in the left panel. ComfyUI opens in your browser (by default at `http://127.0.0.1:8188`). Use **■ Stop** and **↻ Restart** to control it.

> Tip: the ⚙ *Settings*, 🔌 *Launch parameters* and 💾 *Backup* pages are where the manager is tuned to your machine.

#### 🔧 Building from source

```powershell
cargo build --locked --release
```

Run it in the `launcher-src` folder with the Rust MSVC toolchain and Visual Studio C++ Build Tools installed; the executable appears in `target/release`.

[⬆ Back to top](#comfyui-ox-manager)

---

### 🇷🇺 Русский

**ComfyUI Ox Manager** — портативный лаунчер для Windows, который устанавливает, настраивает, запускает и обслуживает [ComfyUI](https://github.com/Comfy-Org/ComfyUI): один файл `.exe`, командная строка не нужна.

#### ✨ Возможности

- 📦 **Установка в один клик** — ComfyUI ставится по пресету («ComfyUI last») или вручную, с выбором версий Python, CUDA и PyTorch.
- 🧠 **«Последнее для ComfyUI»** — менеджер проверяет официальный индекс PyTorch и PyPI и показывает самую свежую связку Python + CUDA + Torch, которая действительно работает с ComfyUI на вашем ПК (проверяются драйвер, видеокарта и наличие бинарных пакетов, а не только номера версий).
- 🛡️ **Защита Torch** — установленные CUDA torch/torchvision/torchaudio и окружение Python никогда не заменяются зависимостями узлов и пакетов (по умолчанию включена, можно отключить).
- 🎮 **Умный выбор CUDA** — несовместимые сборки CUDA (без ядер под вашу карту) блокируются, а версии ниже рекомендуемого ComfyUI cu130+ помечаются.
- 🧩 **Страница Nodes** — установка кастомных узлов из отобранной базы, избранных наборов и ваших GitHub-репозиториев; проверка обновлений узлов.
- 📚 **Страница Packages** — установка дополнительных Python-пакетов в один клик, с той же защитой torch.
- ▶️ **Launch / Stop / Restart** — несколько именованных пресетов запуска (порт, режим VRAM, флаги); ComfyUI открывается в браузере автоматически.
- 🔄 **Updates** — обновление самого ComfyUI, узлов и пакетов в пару кликов.
- 🗂️ **Folders** — несколько независимых установок ComfyUI с переключением между ними.
- 💾 **Backup** — сохранение и восстановление окружения целиком.
- 📝 **Workflows** — просмотр ваших workflow и узлов, которые каждому из них нужны.
- 📊 **Мониторинг в реальном времени** — CPU, температура GPU и VRAM, RAM, сеть, установленные версии Python/PyTorch/CUDA; очистка RAM и памяти GPU в один клик.
- 🧾 **Живой терминал** — полный лог ComfyUI прямо в окне.
- 🌍 **Интерфейс** — английский / русский, тёмная тема, сам менеджер установки не требует.

#### 💻 Требования

- Windows 10/11 x64
- Видеокарта NVIDIA со свежим драйвером (поддерживается и режим CPU)
- Интернет для первой установки (ComfyUI, Python и пакеты скачиваются)

#### 📂 Как пользоваться

1. **Создайте папку** и положите в неё два файла: `comfyui-ox-manager.exe` и, если есть, файл конфигурации (`ComfyUI-OX-Manager-Settings.json`). Всё — ComfyUI, Python и модели — устанавливается рядом с `.exe`.
2. **Запустите** `comfyui-ox-manager.exe`.
3. **Установите ComfyUI**: откройте страницу *Installation* и нажмите **↓ Install** (пресет «ComfyUI last»). Либо используйте *Manual installation*: нажмите **↓ Apply** рядом со строкой *«Latest for ComfyUI»*, затем **↓ Install / Reinstall**. Дождитесь окончания установки в терминале справа.
4. **Установите пакеты и узлы**: откройте страницы *Packages* и *Nodes*, выберите нужное и установите. Галочку **«Сохранять Torch, CUDA и Python»** оставляйте включённой — она не даст сломать CUDA-окружение.
5. **Запустите ComfyUI**: нажмите **▷ Launch** в левой панели. ComfyUI откроется в браузере (по адресу `http://127.0.0.1:8188`). Управление — кнопками **■ Stop** и **↻ Restart**.

> Совет: страницы ⚙ *Settings*, 🔌 *Launch parameters* и 💾 *Backup* — это настройка менеджера под вашу машину.

#### 🔧 Сборка из исходников

```powershell
cargo build --locked --release
```

Выполните в папке `launcher-src` при установленном Rust MSVC и Visual Studio C++ Build Tools; исполняемый файл появится в `target/release`.

[⬆ Наверх](#comfyui-ox-manager)

---

### ⚖️ Credits and third-party components / Благодарности и сторонние компоненты

[ComfyUI](https://github.com/Comfy-Org/ComfyUI) (Comfy-Org, GPL-3.0) · [PyTorch](https://pytorch.org) (BSD) · [uv](https://github.com/astral-sh/uv) (MIT/Apache-2.0) · [Tauri](https://tauri.app) (MIT/Apache-2.0) · [Git for Windows](https://gitforwindows.org) (GPL-2.0) · [WinMemoryCleaner](https://github.com/IgorMundstein/WinMemoryCleaner) (Apache-2.0, RAM cleanup; bundled in `vendor/WinMemoryCleaner`)

ComfyUI Ox Manager is provided as-is and installs third-party components under their own licenses.
ComfyUI Ox Manager распространяется как есть и устанавливает сторонние компоненты по их собственным лицензиям.
