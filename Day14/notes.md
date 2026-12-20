# Day 14 Notes: Running System Commands

## Safe subprocess Use

Pass commands as a list. Do not use `shell=True` with user input.

```python
import subprocess

result = subprocess.run(
    ["uname", "-a"],
    capture_output=True,
    text=True,
    timeout=5,
    check=False,
)
print(result.returncode)
print(result.stdout)
print(result.stderr)
```

## Reusable Command Runner

```python
def run_command(command, timeout=5):
    try:
        completed = subprocess.run(
            command, capture_output=True, text=True,
            timeout=timeout, check=False,
        )
        return {
            "exit_code": completed.returncode,
            "stdout": completed.stdout,
            "stderr": completed.stderr,
        }
    except FileNotFoundError:
        return {"error": f"command not found: {command[0]}"}
    except subprocess.TimeoutExpired:
        return {"error": f"command timed out: {command[0]}"}
```

## Practice Steps

1. Create `command_runner.py` with the reusable function.
2. Create `system_check.py` and import the function.
3. Run `["uname", "-a"]`, `["df", "-h"]`, and `["whoami"]`.
4. Print exit code, stdout, and stderr.
5. Test a missing command such as `["not-a-real-command"]`.
6. Test a timeout with a command like `["sleep", "2"]` and timeout `0.1`.
