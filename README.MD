# Safe Code Executor

A secure Python code execution service that runs untrusted code inside a heavily restricted Docker container.  
Includes a clean Flask API, browser-based UI, and multiple security controls (timeouts, memory limits, no network, read-only FS).



### Execution
 `POST /run` executes Python code safely
 Browser UI at `/` (simple textarea + run button)
 Pretty JSON output

### Security
 Docker isolated execution (per-request container)
 Execution timeout: **10 seconds**
 Memory limit: **128MB**
 Network disabled (`--network none`)
 Read-only root filesystem (`--read-only`)
 Optional ephemeral `/tmp` using `--tmpfs`
 Drops all Linux capabilities
 `no-new-privileges` enabled
 Process count limit (`--pids-limit`)
 Runs as unprivileged UID (`nobody`)
 Maximum code size: **5000 characters**

## Project Structure
safe-code-executor/
├── app.py
├── runner/
│ └── docker_runner.py
├── static/
│ └── index.html
├── requirements.txt
├── README.md
└── .gitignore


---

## Setup & Run

### 1. Install dependencies
python3 -m venv venv
source venv/bin/activate
install required pacakges (flask and etc.,)

## Ensure docker is running
sudo systemctl start docker

## Run the flask server
python app.py

## Open the UI
http://127.0.0.1:5000/

## Security Demonstration Tests

## Timeout
while True:
    pass

## Memory Limit
x = "A" * 1000000000
print("done")

## Blocked Network
import urllib.request
urllib.request.urlopen("http://example.com")

## Read-only Filesystem
with open('/tmp/test.txt', 'w') as f:
    f.write("hacked!")

## the below code is for before-read-only
"docker", "run", "--rm",
            f"--memory={MEMORY_LIMIT}",
            "--network", NETWORK_MODE,
            "-v", f"{tmpdir}:/app:ro",
            IMAGE_NAME,
            "python", "/app/script.py"

## the below code is for read-only

"docker", "run", "--rm",
    f"--memory={MEMORY_LIMIT}",
    "--network", NETWORK_MODE,
    "--read-only",
    "-v", f"{tmpdir}:/app:ro",
    IMAGE_NAME,
    "python", "/app/script.py"


