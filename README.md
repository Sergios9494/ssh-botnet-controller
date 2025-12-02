# Advanced SSH Botnet Controller for Penetration Testing

> ⚠️ **FOR PENETRATION TESTING, AUTHORIZED ACCESS, AND EDUCATIONAL PURPOSES ONLY**

A feature-rich Python SSH botnet controller for managing multiple SSH connections, executing commands across bots, and performing authorized security testing.

## ⚠️ SECURITY & LEGAL NOTICE

**THIS TOOL IS FOR PENETRATION TESTING, AUTHORIZED ACCESS, AND EDUCATIONAL PURPOSES ONLY.**

### ⚠️ IMPORTANT WARNINGS:

- **AUTHORIZED USE ONLY**: Only use on systems you own or have **explicit written permission** to test
- **PENETRATION TESTING**: Intended for authorized penetration testing and security research
- **EDUCATIONAL PURPOSES**: For learning about botnet management, SSH command execution, and security assessment
- **LEGAL COMPLIANCE**: Unauthorized use of botnet controllers may be **illegal** in your jurisdiction
- **RESPONSIBLE USE**: Always comply with local laws and regulations
- **ETHICAL USE**: Use responsibly and ethically - respect privacy and obtain proper authorization

### ⚠️ DISCLAIMER:

**By using this tool, you agree that:**
- You have proper authorization to use this tool on the target systems
- You understand the legal implications of botnet management
- You will not use this tool for malicious purposes
- You accept full responsibility for your actions

**The authors and contributors are not responsible for any misuse of this tool.**

## Features

- ✅ **Multi-Bot Management**: Manage multiple SSH connections simultaneously
- ✅ **Command Execution**: Execute commands on all bots or specific bots
- ✅ **Interactive Bash**: Interactive bash mode for all bots
- ✅ **File Transfer**: Upload and download files to/from bots
- ✅ **Connection Testing**: Test bot connectivity
- ✅ **Persistent Storage**: Save and load botnet configuration
- ✅ **Logging**: Comprehensive logging to file and console
- ✅ **Error Handling**: Robust error handling and recovery
- ✅ **Colored Output**: Color-coded terminal output
- ✅ **Configurable**: Command-line options for customization

## Installation

### Requirements

```bash
# Core dependencies
pip install pexpect colorama

# Optional: For DDoS attack functionality
pip install scapy
```

Or install from requirements.txt:

```bash
pip install -r requirements.txt
```

## Usage

### Basic Usage

```bash
python3 ssh_btonet.py
```

### With Custom Config File

```bash
python3 ssh_btonet.py --config my_botnet.json
```

### Verbose Mode

```bash
python3 ssh_btonet.py --verbose
```

## Menu Options

1. **List Bots** - Display all bots in the botnet
2. **Run Command** - Execute command on all bots
3. **Interactive Bash** - Interactive bash mode for all bots
4. **Add Bot** - Add a new bot to the botnet
5. **Remove Bot** - Remove a bot from the botnet
6. **Test Bot Connection** - Test connection to a specific bot
7. **Execute Command on Specific Bot** - Run command on one bot
8. **Upload File to Bots** - Upload file to all bots
9. **Download File from Bots** - Download file from all bots
10. **DDoS Attack** - Perform DDoS attack (authorized testing only)
11. **Save Botnet** - Save botnet configuration
12. **Load Botnet** - Load botnet configuration
13. **Export Botnet Config** - Export configuration (without passwords)
0. **Exit** - Exit and save botnet

## Command-Line Options

| Option | Short | Description | Default |
|--------|-------|-------------|---------|
| `--config` | `-c` | Botnet configuration file | `botnet.json` |
| `--log` | `-l` | Log file path | `botnet.log` |
| `--verbose` | `-v` | Enable verbose logging | `False` |

## Examples

### Example 1: Basic Usage

```bash
python3 ssh_btonet.py
# Follow the interactive menu
```

### Example 2: Add a Bot

1. Select option `4` (Add Bot)
2. Enter bot IP address
3. Enter SSH port (default: 22)
4. Enter username
5. Enter password

### Example 3: Execute Command on All Bots

1. Select option `2` (Run Command)
2. Enter command (e.g., `whoami`, `ls -la`, `uname -a`)

### Example 4: Interactive Bash

1. Select option `3` (Interactive Bash)
2. Enter bash commands
3. Type `exit` to quit

### Example 5: Upload File

1. Select option `8` (Upload File)
2. Enter local file path
3. Enter remote file path

## Configuration File

The botnet configuration is stored in JSON format:

```json
[
  {
    "host": "192.168.1.100",
    "port": 22,
    "user": "root",
    "password": "password123",
    "added_at": "2025-12-02T13:30:00"
  }
]
```

**Security Note**: The configuration file contains passwords in plain text. Keep it secure!

## Improvements Over Original

1. **Better Error Handling**
   - Comprehensive exception handling
   - Connection retry logic
   - Graceful error recovery

2. **Enhanced Features**
   - Remove bot functionality
   - Test connection feature
   - Execute on specific bot
   - File upload/download
   - Export configuration

3. **Better Code Quality**
   - Object-oriented design
   - Logging system
   - Command-line interface
   - Type hints and documentation

4. **Security**
   - Prominent pentest/authorized/educational disclaimer
   - Password security warnings
   - Export without passwords option

5. **User Experience**
   - Colored output
   - Better menu organization
   - Status indicators
   - Timestamps

## Requirements

- Python 3.6+
- pexpect (required)
- colorama (required)
- scapy (optional, for DDoS functionality)

## License

This project is provided as-is for educational and authorized testing purposes.

## Author

Sergios9494

## Contributing

Contributions, issues, and feature requests are welcome!

