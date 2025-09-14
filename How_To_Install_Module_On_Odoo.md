# How To install a third party app( module ) in odoo 18

## 🖥️ Concept Overview

* You downloaded a module called accounting_module.zip from apps.odoo.com
* It's in your Downloads folder on Windows
* Your server IP is 123.123.123.123
* Your username on the server is ubuntu

### Step 1: Open cmd 

### Step 2: Run the following command:

```bash
scp %USERPROFILE%\Downloads\accounting_module.zip ubuntu@123.123.123.123:/tmp/
```

### Step 3: Login to the remote server

```bash
ssh ubuntu@123.123.123.123
```

### Then run: 

```bash
# Go to a temporary location where you uploaded the zip
cd /tmp

# Unzip the module
unzip accounting_module.zip

# Move the extracted folder to your Odoo addons directory
sudo mv accounting_module /opt/odoo18/odoo/addons
# or wherever your custom addons folder is

# Make sure it's readable by Odoo
sudo chown -R odoo18:odoo18 /opt/odoo18/odoo/addons/accounting_module
sudo chmod -R 755 /opt/odoo18/odoo/addons/accounting_module
```

### Step 4: Verify addons directory(optional)

You can find it in your Odoo config file:

```bash
sudo nano /etc/odoo/odoo.conf
```

Look for the line:

```bash
addons_path = /opt/odoo18/odoo/addons
```

### Step 5: Update odoo app list and install module

* Open odoo via the link, make sure developer mode is activated
* Move to Apps and Update Apps List then activate the new app( module)
