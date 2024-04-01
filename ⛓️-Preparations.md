## ⛓️ Download and Start The Tool
### ⛓️ Run The Provided Setup File
An installation script has been generated so that the tool can now be installed.
```r
sudo bash Setup/Setup.sh
```

### ⛓️ Manual Installation
First of all, a `virtual environment` for Python must be created.
```bash
sudo git clone https://github.com/Jarl-Bjoern/einherjer/
cd einherjer
sudo apt install -y libcurl4-openssl-dev
python3 -m virtualenv venv
source venv/bin/activate
pip3 install -r Setup/requirements.txt
deactivate
```

Sometimes are the following package missing to install `pycurl`.
```bash
sudo apt install -y libcurl4-openssl-dev
```

After that you must install the `chromium` and `chromium-driver` packages.
```bash
sudo apt install -y chromium chromium-driver
```

Since the latest release of Kali, certain global packages still need to be installed, so it is recommended to use the command below.
```bash
cd einherjer
pip3 install -r Setup/requirements.txt
```

### ⛓️ Starting the tool
#### Linux
```bash
sudo python3 Einherjer.py
```

#### Windows
```PowerShell
python Einherjer.py
```