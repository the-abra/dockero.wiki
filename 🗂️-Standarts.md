**Dockero Project Standards for Enhanced Development Experience**

Adhering to a standardized structure when working with Dockero projects significantly improves maintainability, collaboration, and the overall development experience. Below is the recommended baseline for project architecture and container defaults.

---

### 1. **Recommended Project Structure**

```
my-project
├── core
│   └── hello-world.sh          # Core scripts
├── docs
│   ├── LICENSE                 # Licensing information
│   └── USAGE                   # Usage documentation
├── extra
│   └── colors.lib              # Optional libraries or assets
├── .dockero                   # Dockero configuration directory
├── main.sh                    # Project entry point
└── README.md                  # Project overview and instructions
```

---

### 2. **Container Runtime Defaults**

* **Port Mapping:**
  ▪ Host port `80` ➔ Container port `80`

* **Volume Binding:**
  ▪ Host directory `/opt/<container-name>` ➔ Container path `/workspace`

* **Host Integrations:**
  ▪ `DISPLAY` environment variable enabled (supports X11 and Wayland GUIs)
  ▪ Access to `/dev/snd` for audio output (if available)

* **Shell Environment:**
  ▪ Default shell: `sh`

* **User Context:**
  ▪ Default user: Typically `root` (as provided by the image)

* **Naming Convention:**
  ▪ If not explicitly defined, the container name defaults to the image name