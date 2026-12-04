> **Detailed implementation notes.** This page preserves setup and troubleshooting details from the lab record. For the concise project summary, see the [section overview](../README.md).

# 02 — MITRE Caldera installation and troubleshooting

## Goal and environment


## Python package installation failed

The VM used a modern Ubuntu release and its default Python (the saved log shows Python 3.14 initially). A system-wide `sudo pip3 install -r requirements.txt` failed with `externally-managed-environment` (PEP 668). Creating a Python virtual environment avoided modifying system Python, but old pinned Caldera dependencies such as `aiohttp`, `lxml`, `reportlab`, and `donut-shellcode` still generated wheel/compile errors against the newer interpreter versions.

![Package troubleshooting](../screenshots/caldera-and-security-onion-01-pep668-install-error.png)

## Compatible environment attempted

The log shows tests with different interpreters, then a `uv`-managed **Python 3.9.25** environment at `~/caldera/.venv39`:

```bash
# Commands recorded during the working session, shown here for historical documentation:
~/.local/bin/uv python install 3.9
~/.local/bin/uv venv --python 3.9 .venv39
source .venv39/bin/activate
python --version
~/.local/bin/uv pip install --python .venv39/bin/python -r requirements.txt
```

The saved log then recorded dependency installation and Caldera 4.2.0 startup. The lesson is to read dependency version requirements and avoid forcing old pinned packages into a too-new Python interpreter. **The exact steps are historical lab evidence, not recommended as universal installation commands for today's Caldera.**

![Caldera virtual environment](../screenshots/caldera-and-security-onion-04-python39-environment.png)

## Web service and HTTP 500 investigation

Running `python server.py --build` produced an argument error; the saved 4.2.0 command used simply `python server.py`. The server reported that its systems were ready, but browser requests and `curl` initially timed out or returned **HTTP 500**.

Troubleshooting included:

```bash
sudo ss -lntp | grep -E ':(8888|2222)\b'
ps aux | grep '[s]erver.py'
ps -p 3555 -o pid,stat,%cpu,%mem,etime,args
curl -I --max-time 10 http://127.0.0.1:8888/
```

A process had entered the stopped (`T`) state; the log records `sudo kill -CONT 3555`, which returned it to a running state. However, the browser still reported HTTP 500 at that stage. A later series of screenshots shows the login page and browser network traces with some HTTP 200 responses. This supports **access to the login UI and portions of the web app**, not successful authentication, fully healthy plugins, or a simulated adversary operation.

![Initial HTTP 500](../screenshots/caldera-and-security-onion-05-http500.png)

![Caldera UI reached](../screenshots/caldera-and-security-onion-08-login-visible.png)

![Caldera endpoint response trace](../screenshots/caldera-and-security-onion-09-endpoints-network-trace.png)

## Important credential-handling note

The original terminal output printed automatically generated **Red and Blue account passwords and API tokens**. Those values are deliberately **not** reproduced in this repository and no credential-bearing screenshots are included. The original credentials must be treated as exposed to anyone who can view the initial log; rotate them before making the lab accessible or publishing further screenshots.

## Status and validation still needed

**Verified from screenshots:** Python/package debugging, listening-process investigation, login UI appearing, and some HTTP 200 app responses. **Not yet confirmed:** a repeatable clean server restart, plugin health, a test operation, or validated adversary-emulation results. Do not run simulations against systems outside the owned/authorized lab.
