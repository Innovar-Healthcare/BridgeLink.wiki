These instructions will guide you through the migration of Mirth Connect 4.5.2 to BridgeLink 4.5.3 on Linux and Windows
# Prerequisites
Ensure your Mirth Connect Version is 4.5.2

# Assumptions
With these migration guides, assumptions are made on the location of directories. Please ensure the correct directory path.

# Linux
### 1. Download BridgeLink Zip

Use `wget` to download the BridgeLink zip file.  
[Download page](https://www.innovarhealthcare.com/downloads):

```bash
wget https://url
```

---

### 2. Unzip BridgeLink

Extract the contents of the `bridgelink.zip` file:

```bash
sudo tar xvfz bridgelink.zip
```

---

### 3. Move BridgeLink Folder

Move the extracted `bridgelink` folder to the desired location:

```bash
sudo mv bridgelink/ /opt/bridgelink
```

---

### 4. Change Permissions on `conf` Directory

Set read, write, and execute permissions for all users on the `/opt/bridgelink/conf` directory:

```bash
sudo chmod -R 777 /opt/bridgelink/conf
```

---

### 5. Create New Local User and Lock Login

Create a new local user named `bridgelinkuser` without a home directory and prevent it from logging in:

```bash
sudo useradd -M bridgelinkuser
sudo usermod -L bridgelinkuser
```

---

### 6. Set Ownership of BridgeLink Directory

Assign ownership of the entire `/opt/bridgelink` directory to `bridgelinkuser`:

```bash
sudo chown -R bridgelinkuser:bridgelinkuser /opt/bridgelink
```

---

### 7. Stop Old Mirth Service

Stop the existing Mirth service:

```bash
systemctl stop mirthconnect
# or
/opt/mirthconnect/mcservice stop
```

---

### 8. Copy `mirth.properties`

Copy the configuration file from the old Mirth installation:

```bash
cp /opt/mirthconnect/conf/mirth.properties /opt/bridgelink/conf/mirth.properties
```

---

### 9. Copy `.vmoptions` Files

Transfer all `.vmoptions` files:

```bash
cp /opt/mirthconnect/*.vmoptions /opt/bridgelink/
```

---

### 10. Copy CLI Configuration

Copy the Mirth CLI configuration file:

```bash
cp /opt/mirthconnect/conf/mirth-cli-config.properties /opt/bridgelink/conf/mirth-cli-config.properties
```

---

### 11. Copy Files in `appdata` Folder (Including `server.id`)

1. Check the `appdata` path defined in `/conf/mirth.properties`.
2. Create the directory and copy the contents:

```bash
mkdir /opt/bridgelink/appdata
cp -r /opt/mirthconnect/appdata/* /opt/bridgelink/appdata
```

---

### 12. Copy Advanced Plugins (e.g., SSL Plugin)

Check the Extensions page in the Mirth UI for required plugins. Example:

```bash
cp -r /opt/mirthconnect/extensions/ssl-setting /opt/bridgelink/extensions/ssl-setting
```

---

### 13. Update `plugin.xml` with Compatible Mirth Versions

Update plugin version tags in all `plugin.xml` files:

```bash
find /opt/bridgelink/extensions/ -type f -name plugin.xml -exec sed -i 's|<mirthVersion>4.5.2</mirthVersion>|<mirthVersion>4.5.2, 4.5.3, 4.5.4</mirthVersion>|g' {} +
```

---

### 14. Copy Files in `custom-lib`

Copy custom libraries:

```bash
cp -r /opt/mirthconnect/custom-lib/* /opt/bridgelink/custom-lib
```

---

### 15. Check for Other Custom Folders

Manually verify and transfer any additional custom folders if necessary.

---

### 16. Set Ownership Again

Re-assign ownership to ensure permissions are correctly set:

```bash
sudo chown -R bridgelinkuser:bridgelinkuser /opt/bridgelink
```

---
### 17. Create BridgeLink Service

```bash
sudo bash -c "echo '[Unit]
Description=BridgeLink
After=network.target
[Service]
Type=forking
User=bridgelinkuser
Group=bridgelinkuser
ExecStart=/opt/bridgelink/blservice start
ExecStop=/opt/bridgelink/blservice stop
ExecRestart=/opt/bridgelink/blservice restart
TimeoutSec=60
[Install]
WantedBy=multi-user.target' > /usr/lib/systemd/system/bridgelink.service" 

sudo systemctl enable bridgelink
```

### 18. Start New BridgeLink or Reboot

Start the BridgeLink service or reboot the system:

```bash
sudo systemctl start bridgelink
```


# Windows
### 1. Download BridgeLink Windows Installer
Download the desired version from [here](https://www.innovarhealthcare.com/downloads)

### 2. Install BridgeLink to the desired Directory
Uncheck the box "Run BridgeLink" so that it does NOT launch at the end of installation. 

### 3. Stop your existing Mirth Connect Server

### 4. Copy mirth.properties from your original Mirth installation
Copy mirth.properties from your current Mirth folder (C:\Program Files\Mirth Connect\conf) to the new Bridgelink conf folder (C:\Program Files\BridgeLink\conf)

### 5. Copy and rename vmoptions files from your original Mirth installation
Copy mcservice.vmoptions and mcserver.vmoptions from your current Mirth folder to the new Bridgelink folder (C:\Program Files\BridgeLink)
* Rename them to blservice.vmoptions and blserver.vmoptions, respectively

### 6. Copy appdata folder from your original Mirth installation
Copy the appdata folder from your current Mirth folder to the new Bridgelink folder (C:\Program Files\BridgeLink)

### 7. Copy mirth-cli-config.properties from your original Mirth installation
Copy mirth-cli-config.properties from your current Mirth folder to the new Bridgelink conf folder (C:\Program Files\BridgeLink\conf)

### 8. Copy any files in custom-lib from your original Mirth installation
Copy all files from the custom-lib folder from your current Mirth folder (C:\Program Files\Mirth Connect\custom-lib) to the new Bridgelink  custom-lib folder (C:\Program Files\BridgeLink\custom-lib) 

### 9. Copy plugins and Update plugin.xml version
If you have commercial plugins installed for your current Mirth installation, please copy the appropriate extension folders to the new Bridgelink folder (C:\Program Files\BridgeLink\extensions) and make sure the new Bridgelink version (i.e. 4.5.3) is added in the plugin.xml

### 10. Start BridgeLink Service
Start the Bridgelink service and check the mirth.log file.

***

NOTE: Some references to "mirth" are maintained to ease migration between the two products.