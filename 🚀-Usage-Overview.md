```
Usage 🪬 :

dockero net      <command> [<args>]                          Manage Docker networks (new, delete, add, remove, rename, list).
dockero run      <name> [<image>]                            Run an existing container or create a new one.
dockero list     [-img]                                      List containers or images.
dockero stop     <container> [--timeout <seconds>]           Stop a container with an optional delay.
dockero setup    <project-path>                              Set up a containerized environment for a project. (.dockero)
dockero start    <container> [-c <command>]                  Start a container, optionally with a custom command.
dockero export   <container-name>                            Export a container as a .tar archive to $HOME.
dockero import   </path/to/archive.tar>                      Import a .tar archive as a container image.
dockero rename   <old-name>[:tag] <new-name>[:tag] [-img]    Rename an existing container or image.
dockero remove   <container|image>[:tag]                     Remove a container(s) or an image(s).
```

💡 *Tip:* Use `dockero help <command>` for detailed information about a specific subcommand.

---

## 🔹 Commands & Examples

### **1. Manage Networks**

```
dockero net new <network>
dockero net delete <network>
dockero net add <container> <network>
dockero net remove <container> <network>
dockero net rename <network> <new_name>
dockero net list
```

**Examples:**

```bash
dockero net new mynetwork
dockero net add mycontainer mynetwork
dockero net list
```

---

### **2. Run Containers**

```
dockero run <name>
dockero run <name> <image>
```

* Launch an existing container by `<name>`.
* If the container does not exist, it creates a new one from the specified image or defaults to `<name>` as the image.
* **Default setup:**

  * Port Mapping: Host 80 → Container 80
  * Volume Binding: `/opt/<name>` → `/workspace`
  * Host Integrations:

    * `DISPLAY` environment variable for GUI
    * `/dev/snd` device for audio output

---

### **3. List Resources**

```
dockero list
dockero list -img
```

* Lists running and stopped containers.
* Lists available Docker images.

---

### **4. Start Containers**

```
dockero start <container>
dockero start <container> -c <command>
```

* Starts a container, optionally running a custom command inside it.

---

### **5. Stop Containers**

```
dockero stop <container>
dockero stop <container> --timeout <seconds>
```

* Gracefully stops a container, with an optional delay.

---

### **6. Setup Project Environment**

```
dockero setup <project-path>
```

* Reads `.dockero` config from the given path.
* **Config fields:**

  * `port` → Host\:Container mapping (e.g., `8080:80`)
  * `env`  → Volume binding (`<host_path>:<container_path>`), defaults to `$PWD:/workspace`

---

### **7. Export & Import**

```
dockero export <container-name>
dockero import </path/to/archive.tar>
```

* Export a container as `.tar` to `$HOME`.
* Import an image from a `.tar` archive.

---

### **8. Rename Containers & Images**

```
dockero rename <old-name> <new-name>
dockero rename <old-name:tag> <new-name:tag> -img
```

* Rename either containers or images.

---

### **9. Remove Containers & Images**

```
dockero remove <container|image>[:tag]
```

* Removes one or more containers/images.

---

## 📄 Notes

* All commands include **clear logging** via `log.sub`, `log.warn`, `log.hint`, and `log.endline`.
* Network renaming is handled by creating a new network and reconnecting containers, as Docker does not support direct renaming.
