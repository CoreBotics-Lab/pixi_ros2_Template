# Pixi ROS 2 Workspace Template

A reproducible, fully isolated **ROS 2 + RoboStack** development template powered by [Pixi](https://pixi.sh).

Provides Docker-like workspace isolation with **100% native hardware access** (NVIDIA/AMD GPUs, displays, USB sensors, serial devices) and zero host system pollution.

---

## Features

- **Isolated & Reproducible**: Powered by RoboStack and Pixi. No `sudo apt` or `rosdep` pollution on the host.
- **Automated Setup & Distro Switching**: `./setup_workspace` installs Pixi if missing, queries `docs.ros.org` and RoboStack for available distributions, resolves the recommended Python version, and configures editor tooling automatically.
- **Dynamic Fast Builds**: Custom build scripts supporting single packages, wildcards (`build my_pkg*`), and clean builds (`clean all`).
- **Tab Autocompletion**: Package name completion works automatically inside `pixi shell` (`build <TAB>`).
- **VS Code Pre-configured**:
  - C++ IntelliSense via **Clangd** with automatic compile command indexing.
  - Python diagnostics via **Pyrefly** & Pylance.
  - Interactive Debugging for C++ nodes, Python nodes, and GDB attach.
  - Recommended extensions bundle in `.vscode/extensions.json`.
- **Wayland / Multi-Monitor Fix**: Built-in environment activation variables that eliminate Qt/OGRE viewport flickering in RViz2 and Gazebo Harmonic on high-DPI and fractional scaling setups.

---

## Ubuntu Setup (Native)

### 1. Clone & Setup Workspace
Clone this template without its `.git` history and run `setup_workspace`:
```bash
mkdir my_robot_ws
cd my_robot_ws
git clone --depth 1 https://github.com/CoreBotics-Lab/pixi_ros2_Template.git .
rm -rf .git
git init   # Optional: initialize fresh git history for your own project
./setup_workspace
```

> [!TIP]
> **Creating a new GitHub repository?** You can also click **Use this template → Create a new repository** at the top of this repo on GitHub, then clone your new repository and run `./setup_workspace`.

Running `./setup_workspace` without arguments displays the available ROS 2 distributions and lets you select one interactively (or pass it directly, e.g. `./setup_workspace jazzy`). This script automatically installs [Pixi](https://pixi.sh) if it is not already on your system, syncs the workspace name in `pixi.toml` to your folder name, installs the ROS 2 environment, and configures the matching Python version across `pixi.toml`, `.vscode/settings.json`, and `pyrefly.toml`.

> [!NOTE]
> If `setup_workspace` installed Pixi for the first time and `pixi` is not found in your current terminal afterwards, close and reopen your terminal or run `exec bash` to reload your `PATH`.

### 2. Enter Environment & Build
```bash
pixi shell
```
Inside the shell, your ROS 2 environment is active and custom helper commands are ready:
```bash
# Build all packages with symlink-install
build

# Build specific packages (supports TAB completion)
build <package_name>

# Build with debug symbols
debug <package_name>

# Clean build artifacts
clean all
```

---

## Windows Setup (via WSL2)

Windows users can run this template with full GPU acceleration, GUI display support (WSLg), and native Linux performance using WSL2.

### Step 1: Install WSL2 and Ubuntu
1. Open **PowerShell** as **Administrator** on Windows 10/11.
2. Run the following command (Ubuntu 24.04 is recommended by default):
   ```powershell
   wsl --install -d Ubuntu-24.04
   ```
3. Restart your computer if prompted by Windows.
4. After restarting, Ubuntu will launch in a terminal window. Follow the prompt to create your Linux username and password.

### Step 2: Open Ubuntu Terminal
For subsequent sessions, open Ubuntu by either:
- Searching for **Ubuntu** in the Windows Start menu.
- Opening **Windows Terminal** and selecting the Ubuntu profile.

### Step 3: Clone and Launch the Workspace
Create your workspace in your Linux home directory (avoid cloning directly onto Windows drive paths like `C:\` or `/mnt/c/` for optimal file I/O performance) using either **Use this template** on GitHub or a shallow clone without `.git` history, then run `setup_workspace`:
```bash
mkdir ~/my_robot_ws
cd ~/my_robot_ws
git clone --depth 1 https://github.com/CoreBotics-Lab/pixi_ros2_Template.git .
rm -rf .git
./setup_workspace
exec bash   # Reload PATH if Pixi was installed for the first time
pixi shell
```
*(You can also pass a distribution directly, e.g. `./setup_workspace jazzy` or `./setup_workspace lyrical`.)*

### Step 4: VS Code Integration (Recommended)
1. Install [VS Code](https://code.visualstudio.com/) on Windows.
2. Install the **WSL** extension (`ms-vscode-remote.remote-wsl`) from the VS Code Marketplace.
3. Inside your Ubuntu terminal, navigate to your workspace directory and launch VS Code:
   ```bash
   cd ~/my_robot_ws
   code .
   ```
   > [!TIP]
   > If running `code .` outputs `command not found: code`, open VS Code on Windows, press `Ctrl+Shift+P` (or `F1`), select **WSL: Connect to WSL**, and open the folder `~/my_robot_ws`. This initializes the VS Code WSL server agent and registers the terminal shortcut permanently.

   VS Code will connect directly into your WSL2 Linux workspace with all template settings, Clangd, and Pyrefly tooling pre-configured. Graphical applications (RViz2, Gazebo) launched from the terminal will open seamlessly on your Windows desktop via WSLg.

### Troubleshooting: Slow Download Speeds in WSL2
WSL2 uses a virtual NAT adapter by default, which can throttle `pixi install` download speeds on certain Wi-Fi drivers, VPNs, or IPv6 routes. If package downloads are unusually slow:

1. **Enable Mirrored Networking on Windows**:
   - Press `Win + R`, run `notepad %USERPROFILE%\.wslconfig`, and add:
     ```ini
     [wsl2]
     networkingMode=mirrored
     dnsTunneling=true
     autoProxy=true
     ```
   - Save the file, then restart WSL from Windows PowerShell or Command Prompt:
     ```powershell
     wsl --shutdown
     ```

2. **Disable IPv6 in Ubuntu (if CDN routing hangs on IPv6)**:
   Reopen your Ubuntu terminal and apply the change for the current session:
   ```bash
   sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
   sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
   ```
   To make this change **persistent** across WSL restarts:
   1. Create `/etc/sysctl.d/99-disable-ipv6.conf` with both rules:
      ```bash
      sudo tee /etc/sysctl.d/99-disable-ipv6.conf <<'EOF'
      net.ipv6.conf.all.disable_ipv6=1
      net.ipv6.conf.default.disable_ipv6=1
      EOF
      ```
   2. Reload `sysctl` settings immediately:
      ```bash
      sudo sysctl --system
      ```
   3. Verify IPv6 is disabled (both commands should output `1`):
      ```bash
      cat /proc/sys/net/ipv6/conf/all/disable_ipv6
      cat /proc/sys/net/ipv6/conf/default/disable_ipv6
      ```

---

## Testing the Setup

To verify that the ROS 2 daemon, middleware, and pub/sub communication are operating correctly, open two terminals and run:

**Terminal 1 (Publisher):**
```bash
cd ~/my_robot_ws
pixi shell
ros2 run demo_nodes_py talker
```

**Terminal 2 (Subscriber):**
```bash
cd ~/my_robot_ws
pixi shell
ros2 run demo_nodes_py listener
```

Alternatively, you can execute them directly without entering the shell using `pixi run`:

**Terminal 1 (Publisher):**
```bash
cd ~/my_robot_ws
pixi run ros2 run demo_nodes_py talker
```

**Terminal 2 (Subscriber):**
```bash
cd ~/my_robot_ws
pixi run ros2 run demo_nodes_py listener
```

---

## Switching Between ROS 2 Distros

This template defaults to **ROS 2 Jazzy** (LTS), but switching between distributions (such as transitioning from `jazzy` to `lyrical`) can be performed either automatically via `./setup_workspace` or manually.

### One-Command Quick Switch
From the workspace root directory (or by invoking the script by path), run `./setup_workspace` for interactive selection or pass your target distribution directly:

```bash
cd ~/my_robot_ws
./setup_workspace lyrical
```

What `setup_workspace` does:
- Fetches active and end-of-life ROS 2 distributions from `docs.ros.org` (filtered by RoboStack availability) and marks the most mature LTS with at least 18 months of support remaining as `[Recommended]`.
- Validates that `https://prefix.dev/robostack-<distro>` exists before modifying any files.
- Syncs the workspace `name` in `pixi.toml` to the folder name.
- If the target distro is already installed in `.pixi/` and its Python version matches, skips reinstallation.
- Otherwise, updates `pixi.toml` and `.vscode/settings.json`, cleans `pixi.lock`, `build/`, `install/`, `log/`, and `.pixi/`, resolves the recommended Python version from `docs.ros.org` and Ubuntu's Launchpad archive (falling back to `*` if RoboStack lacks that Python ABI), runs `pixi install`, and syncs the installed Python version across `pixi.toml`, `.vscode/settings.json`, and `pyrefly.toml`.

> [!NOTE]
> If `setup_workspace` installed Pixi for the first time and `pixi` is not found in your current terminal afterwards, close and reopen your terminal or run `exec bash` to reload your `PATH`.

### Manual Switch Instructions

If you prefer updating configurations manually:

#### 1. Update `pixi.toml`
- Change channel URL:
  ```toml
  channels = ["https://prefix.dev/robostack-lyrical", "conda-forge"]
  ```
- Replace package prefixes from `ros-jazzy-*` to `ros-lyrical-*`:
  ```toml
  [dependencies]
  ros-lyrical-desktop = "*"
  ros-lyrical-xacro = "*"
  ros-lyrical-urdf = "*"
  ros-lyrical-tf-transformations = "*"
  ros-lyrical-slam-toolbox = "*"
  ros-lyrical-ros-gz-sim = "*"
  ros-lyrical-ros-gz-bridge = "*"
  ros-lyrical-robot-localization = "*"
  ros-lyrical-joint-state-publisher-gui = "*"
  ros-lyrical-nav2-lifecycle-manager = "*"
  ros-lyrical-rmw-cyclonedds-cpp = "*"
  ```

#### 2. Update Editor & Type-Checker Configurations
- In `.vscode/settings.json`, update `"ros.distro": "lyrical"`.
- If the target distribution uses a different Python version, update `python` in `pixi.toml`, the `site-packages` paths in `.vscode/settings.json`, and `python-version` / `search-path` in `pyrefly.toml`.

#### 3. Clean and Reinstall Environment
```bash
rm -f pixi.lock
rm -rf build/ install/ log/ .pixi/
pixi install
pixi run build
```

---

## Workspace Structure

```text
├── .clangd                # Clangd language server flags and configuration
├── .vscode/               # Pre-configured tasks, launch profiles, and recommended extensions
├── bash_scripts/          # Build and autocompletion helper scripts
├── dds_config/            # Workspace CycloneDDS XML configuration
├── src/                   # Place your ROS 2 packages here
├── pixi.toml              # Pixi environment & dependencies specification
├── pyrefly.toml           # Python type-checking configuration
└── setup_workspace        # Helper script to setup and switch ROS 2 distributions
```
