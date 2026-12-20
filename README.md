# Ethical Hacking Task 1 - Lab Setup

## Lab option chosen
The provided practice target: Vidyanta Notice Board,
a small Node.js app with no dependencies.
It runs only on my own laptop at http://127.0.0.1:4871
Nothing outside my own machine was tested.

## How to start it
1. Open PowerShell in the practice-target folder
2. Run: node server.js
3. Open http://127.0.0.1:4871 in the browser
4. Stop it with Ctrl + C in PowerShell

## Where each file is
- rules-of-engagement.pdf - signed and dated before testing
- diagrams/lab-topology.png - lab diagram
- diagrams/lab-topology.mmd - diagram source
- lab-record.xlsx - inventory, isolation checks, session log
- evidence/isolation-check.txt - isolation check output
- evidence/listening-ports.txt - listening ports output
- evidence/phone-test.png - phone could not open the target
- checklist.md - task checklist

## Notes
- The target is bound to 127.0.0.1 only, so a phone on
  the same Wi-Fi could not open it. See the phone test.
- No real websites, accounts or other people's devices
  were tested.