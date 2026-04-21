## Project

Python CLI tool that SSHes into a remote Linux server and reports
infrastructure health. Checks Docker, Nginx, disk, and memory.

## Stack

Python 3.11+, Paramiko, Click or Typer, Rich.

## Key Files

- `depcheck/cli.py` — entry point and CLI flags
- `depcheck/checks.py` — SSH connection and all health check logic
- `depcheck/reporter.py` — Rich-based terminal output

## Commands

pip install -e .
depcheck run --host <ip> --user <user> --key <path-to-pem> --port 22

## Conventions

- All SSH logic lives in checks.py, never in cli.py
- Reporter only formats and prints, never computes thresholds
- Thresholds: >80% disk/memory = warning, >90% = critical
- Stopped or unhealthy containers always = critical

## Do Not

- Add dependencies without asking
- Put formatting logic in checks.py
- Catch SSH exceptions silently — surface them to the user

## Tests

- pytest for unit tests
- Mock SSH responses with unittest.mock, never hit a real server in tests

