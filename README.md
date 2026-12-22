# stop-machine

stop-machine is a small Python state machine with three states: GREEN, AMBER and RED. It moves forward one state at a time, and once it reaches RED, its public methods will not move it out again.

It explores one question: after a program has recorded "stop", can an ordinary call undo it? In some programs, a later retry or reset could. Here the reset is refused, and the tests show it.

The core is one short file, [stop_machine.py](stop_machine.py). It uses only Python's standard library.

```mermaid
stateDiagram-v2
    accTitle: The three states of stop-machine
    accDescr: The machine starts at GREEN, advances to AMBER, then advances to RED. From AMBER it can reset to GREEN. No arrow leaves RED.
    [*] --> GREEN
    GREEN --> AMBER: advance
    AMBER --> RED: advance
    AMBER --> GREEN: reset
```

In words: the machine starts at GREEN, advances to AMBER, then to RED. It can reset from AMBER to GREEN. Nothing leads out of RED.

## Try it

You need Git and Python 3.10 or later. On Windows, type `py` wherever you see `python3`.

1. Download the code:

   ```bash
   git clone https://github.com/LalaSkye/stop-machine.git
   cd stop-machine
   ```

2. In that folder, save this as `try_it.py`:

   ```python
   from stop_machine import StopMachine, TerminalStateError

   machine = StopMachine()
   print(machine.state)

   machine.advance()
   print(machine.state)

   machine.advance()
   print(machine.state)

   try:
       machine.reset()
   except TerminalStateError as error:
       print("TerminalStateError:", error)

   print(machine.state)
   ```

3. Run it:

   ```bash
   python3 try_it.py
   ```

You should see:

```text
State.GREEN
State.AMBER
State.RED
TerminalStateError: cannot reset RED
State.RED
```

The error is the expected result. The reset was refused, and the machine is still RED.

## How it behaves

| Call | From GREEN | From AMBER | From RED |
|---|---|---|---|
| `advance()` | moves to AMBER | moves to RED | raises `TerminalStateError` |
| `transition_to(target)` | AMBER only | RED only | raises `TerminalStateError` |
| `reset()` | stays GREEN | returns to GREEN | raises `TerminalStateError` |

From GREEN or AMBER, a target other than the next state raises `InvalidTransitionError`. To start again after RED, create a new `StopMachine`.

If several threads share one machine, a lock makes these calls take turns.

## Use it in your code

Check the machine before each piece of work. In this small example, every job moves the machine one step towards RED:

```python
from stop_machine import StopMachine

machine = StopMachine()

for job in ["first", "second", "third"]:
    if machine.is_terminal:
        print("Stopped before:", job)
        break
    print("Running:", job)
    machine.advance()
```

It prints:

```text
Running: first
Running: second
Stopped before: third
```

The check is what stops the work. Without it, the third job would still run.

## Run the tests

The tests use pytest. A virtual environment keeps it separate from your other Python projects.

On macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pytest
python -m pytest test_stop_machine.py -v
```

On Windows, in PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\python -m pip install pytest
.venv\Scripts\python -m pytest test_stop_machine.py -v
```

All 29 tests should pass.

To see how the reset rule is tested, open [test_stop_machine.py](test_stop_machine.py) and find `test_reset_from_red`. A second test, `test_advance_reset_race_cannot_leave_red_as_green`, checks the same rule when two threads call the machine at once.

## What it cannot do

The machine records a state. It does not halt your program, so your own code must check the state and act on it.

It also runs inside your Python program. Other code in that program can bypass the public methods and change the stored state directly. Stopping that would need a control outside the program, which this project does not provide. [CEILING.md](CEILING.md) shows an example.

This is a research example and has not been certified or shown to be ready for production. [NON-CLAIMS.md](NON-CLAIMS.md) lists the limits in full.

## Also in this repository

[adversarial_surface_gate.py](adversarial_surface_gate.py) is a separate experiment that checks text for certain phrases. The state machine does not depend on it. As of 22 December 2026, some of its tests fail on `main`, so the overall automated check is marked as failed. The state machine's own tests pass in that same check, on Python 3.10, 3.11 and 3.12.

## Share a result or ask a question

If you run the tests, or find a way out of RED through the public methods, please [open an issue](https://github.com/LalaSkye/stop-machine/issues). Results from other people are welcome, whether they agree with ours or not.

It helps to include:

- the version you tested, shown by `git rev-parse HEAD`
- your operating system and Python version
- the command you ran and what you saw

For a security concern, follow [SECURITY.md](SECURITY.md).

## Author and licence

Created by Ricky Dean Jones, AlvianTech.

Released under the [MIT Licence](LICENSE).
