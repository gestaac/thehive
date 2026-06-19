

### Phase 1: System Preparation

Before installing any software, you must ensure your Windows 10 Pro machine is configured to support modern containerization.

### 1. Enable Hardware Virtualization
1. Restart your computer and enter your BIOS/UEFI settings (usually by pressing `F2`, `F12`, `Del`, or `Esc` during startup).
2. Locate the **Virtualization Technology** setting (often called Intel VT-x or AMD-V) and ensure it is **Enabled**.
3. Save changes and boot into Windows.
*(You can verify this in Windows by opening Task Manager > Performance tab > CPU. Look for "Virtualization: Enabled" in the bottom right.)*

### 2. Enable WSL 2 (Windows Subsystem for Linux)
WSL 2 allows Docker to run natively on Windows with near bare-metal Linux performance.
1. Open the **Start Menu**, search for **PowerShell**, right-click it, and select **Run as administrator**.
2. Run the following command to install WSL and the default Ubuntu distribution:

```

```text
[file-tag: TheHive_Win10_Installation_Guide.md]

```powershell
   wsl --install

```

3. Restart your computer if prompted.

---

## Phase 2: Installing Docker Desktop

Docker Desktop provides the engine required to spin up TheHive and its dependencies simultaneously.

1. **Download:** Go to the official Docker website: [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/) and download the "Docker Desktop for Windows" installer.
2. **Install:** Run the installer executable.
* **Important:** During installation, make sure the option **"Use WSL 2 instead of Hyper-V (recommended)"** is checked.


3. **Launch:** Once the installation finishes, launch **Docker Desktop** from your Start menu.
4. **Accept Terms:** Accept the service agreement and complete the initial setup wizard (you can skip signing in).
5. **Verify:** Look for the green "Engine running" icon in the bottom-left corner of the Docker Desktop application.

---

## Phase 3: Downloading TheHive Configuration

Instead of writing complex configuration files manually, we will use the official pre-configured Docker templates provided by the developers of TheHive (StrangeBee).

### Option A: If you have Git installed (Recommended)

1. Open **Command Prompt** or **PowerShell**.
2. Navigate to your Documents folder (or any preferred directory):
```powershell
cd Documents

```


3. Clone the official repository:
```powershell
git clone [https://github.com/StrangeBeeCorp/docker.git](https://github.com/StrangeBeeCorp/docker.git)

```



### Option B: If you do not have Git installed

1. Open your web browser and go to: [https://github.com/StrangeBeeCorp/docker](https://github.com/StrangeBeeCorp/docker)
2. Click the green **"<> Code"** button and select **"Download ZIP"**.
3. Extract the downloaded ZIP file into your `Documents` folder. Rename the extracted folder to `docker`.

---

## Phase 4: Launching TheHive

Now that you have the configuration files, you can instruct Docker to download and start TheHive along with all its required databases.

1. Open **PowerShell** or **Command Prompt**.
2. Navigate into the specific testing directory you just downloaded:
```powershell
cd Documents\docker\thehive\testing

```


*(If you used the ZIP method, the path might be slightly different, such as `Documents\docker-main\thehive\testing`)*
3. Execute the Docker Compose command to build and start the environment in the background (`-d` means detached mode):
```powershell
docker compose up -d

```


4. **Wait:** Docker will now download several large images (TheHive, Cassandra, Elasticsearch, MinIO, Cortex). This can take **5 to 15 minutes** depending on your internet speed.
5. Once the downloads finish, the terminal will show that the containers are "Started".

---

## Phase 5: Accessing TheHive

The databases (especially Cassandra and Elasticsearch) take a moment to initialize the first time they are booted.

1. Wait about **2 to 3 minutes** after the `docker compose up -d` command finishes.
2. Open your web browser (Chrome, Edge, Firefox).
3. Navigate to: `http://localhost:9000`
4. You should see TheHive login screen. Log in using the default administrator credentials:

| Field | Credential |
| --- | --- |
| **Username** | `admin@thehive.local` |
| **Password** | `secret` |

*(Note: If the page fails to load, wait another minute and refresh. The databases are likely still starting up in the background).*

---

## Phase 6: Connecting Wazuh (VM) to TheHive (Host OS)

Since you are running Wazuh in a VirtualBox VM and TheHive on your Windows 10 Host, they need to communicate over the network. `localhost` will not work because `localhost` inside the VM refers only to the VM itself.

To send alerts from the Wazuh VM to TheHive on Windows:

1. **Find your Windows IP Address:**
* Open Command Prompt on Windows and type `ipconfig`.
* Look for your main network adapter (e.g., "Wireless LAN adapter Wi-Fi" or "Ethernet adapter") and note the **IPv4 Address** (e.g., `192.168.1.15`).


2. **Configure VirtualBox Network:**
* Ensure your Wazuh VM's network adapter is set to **Bridged Adapter**. This puts the VM on the same physical network as your Windows host.


3. **Wazuh Integration Configuration:**
* When setting up the integration inside your Wazuh `ossec.conf` file, you must point the `<url>` parameter to your Windows machine's IP address, like this:
```xml
<integration>
  <name>custom-wazuh2thehive</name>
  <hook_url>[http://192.168.1.15:9000/api/alert](http://192.168.1.15:9000/api/alert)</hook_url>
  <api_key>YOUR_THEHIVE_API_KEY</api_key>
  ...
</integration>

```




4. **Windows Firewall Check:**
* If Wazuh fails to send alerts, Windows Defender Firewall might be blocking incoming traffic on port `9000`. You may need to create an Inbound Rule in Windows Firewall to allow TCP traffic on port `9000`.



---

### How to Shut Down TheHive

When you are done testing and want to free up your computer's RAM, do not just close Docker Desktop. Stop the containers gracefully:

1. Open PowerShell and navigate back to the testing directory: `cd Documents\docker\thehive\testing`
2. Run: `docker compose down`
"""

file_path = "TheHive_Win10_Installation_Guide.md"
with open(file_path, "w", encoding="utf-8") as f:
f.write(markdown_content)

print(f"[file-tag: {file_path}]")

```
Your Markdown file is ready
[file-tag: code-generated-file-0-1781840954943309259]

I have generated a comprehensive guide tailored for your Windows 10 Pro environment. It covers the necessary system prerequisites (like WSL 2 and Virtualization), the Docker Desktop installation, running TheHive using the official configurations, and crucial networking steps for allowing your Wazuh virtual machine to securely send alerts to your host OS.

```
