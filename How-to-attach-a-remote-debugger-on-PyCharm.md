# Description
Tells you how to attach a debugger on a running python process

# Instructions

1. On the top-right corner of the IDE window, click "Edit Configurations"
2. Click the + icon, and then select `Python`
3. Enter the following details

|Field|Value|
|:-----|:----|
|Name| localhost|
|Script Path| $PATH/ai-sports/venv/bin/coderone-dungeon|
|Parameters| --interactive wizard_agent|
|Environment Variables| PYTHONUNBUFFERED=1|
|Python interpreter|Python 3.8|
|Working directory|$PATH/ai-sports/venv/bin|

Notes: Replace `$PATH` with the absolute path to venv

# Usage
1. When running the code, press the bug icon on the top-right corner of the screen
2. Ensure that you have breakpoints
3. When the breakpoint is executed, ensure that the game is paused
