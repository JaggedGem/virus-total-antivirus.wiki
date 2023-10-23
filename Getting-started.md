# Prerequisites
- Python 3.6+
- Required Python libraries (install with `pip install -r requirements.txt`):
  - `requests`
  - `watchdog`
  - `tkinter` (for GUI functionality) required
  
# Installation

1. Clone this repository:
```bash
git clone https://github.com/JaggedGem/virus-total-antivirus.git
```
```bash
cd virus-total-antivirus
```
Edit the `config.json` file with your VirusTotal API key and folder paths to monitor.

Run the main script to scan a single file:
```bash
python main.py /path/to/your/file
```
To continuously monitor specified folders for new files and automatically scan them, run the watcher script:
```bash
python watcher.py
```

# Features

- **VirusTotal Integration**: Scan files for malware or suspicious content using VirusTotal's API v3.

- **Continuous Monitoring**: Automatically scan new files in specified folders with the watcher.py script.

- **Executable Package**: Both main.py and watcher.py are packaged into executables for your convenience.

- **Detailed Reports**: Receive comprehensive VirusTotal reports, including detected threats.

- **Simple Configuration**: Easily configure the tool by editing the config.json file.

# Usage
Use the method above or download the latest [release](https://github.com/JaggedGem/virus-total-antivirus/releases). Download the .exe file and run it! You will then be asked your VirusTotal API Key which you can find [here](https://www.virustotal.com/gui/my-apikey). And what folders you want to watch to automatically scan new files.