# AuthProbe
AauthProbe is a multithreaded brute force login tool, supporting various protocols to attack. This tool is dedicated to security researchers and pentesters to perform brute force attacks in controlled and safe environemnts.

Currently supported modules:    telnet, ssh, ftp, smb, smtp, pop3, mysql, postgresql
(some modules may be slow, due to protocol's implementation).
## Requirements
Several python libraries are required for this script to run. To install them, in terminal run:
```bash
pip install -r requirements.txt
```
## Usage
Usage: `authprobe.py USERNAME@IP [-h] -p PASSWORDLIST [-n NUMPORT] [-t THREADS] -s SERVICE`

Options:
*  -h, --help    (show this help message and exit)
*  -p, --passwordlist PASSWORDLIST    (passwordlist to iterate through)
*  -n, --numport NUMPORT    (custom port number for selected service)
*  -t, --threads THREADS    (threads used to attack (default=8))
*  -s, --service SERVICE    (target service to attack)

## Examples
Examples:
```bash
python3 authprobe.py user@127.0.0.1 -p passwords.txt -s telnet
python3 authprobe.py postgres@127.0.0.1 -p passwords.txt -s postgresql -n 5555 -t 12
```
## Example Output
```python
     _         _   _       ____            _
    / \  _   _| |_| |__   |  _ \ _ __ ___ | |__   ___
   / _ \| | | | __| '_ \  | |_) | '__/ _ \| '_ \ / _ \
  / ___ \ |_| | |_| | | | |  __/| | | (_) | |_) |  __/
 /_/   \_\__,_|\__|_| |_| |_|   |_|  \___/|_.__/ \___|

[*] Starting authprobe on 127.0.0.1, Target Username: ftpuser
[*] Attacking FTP on port 21...

[+] SUCCESS | The FTP password is: test
 89%|█████████████████████████████████████████████████████████████████████████▏        | 91/102 [00:30<00:03,  2.98it/s]
```
---
## Disclaimer
Any illegal use of this tool could be met with consequences.
