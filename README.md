Full Battery reminder with sound for those who need it

Run the file by following the steps below:

Step 1: Right-click → Run with PowerShell (or from a terminal:
powershell -ExecutionPolicy Bypass -File "C:\Path\BatteryFullReminder.ps1")
Make it automatic at sign-in (recommended):

Press Win + R, type shell:startup, press Enter.

Create a shortcut to:
powershell -ExecutionPolicy Bypass -File "C:\Path\BatteryFullReminder.ps1"

Step 2: Schedule the Script to Run Automatically
Open Task Scheduler via Search (Windows + S).
In the right-hand pane, click Create Task.
Under the General tab:
Name your task (e.g., Full Battery Level Alert)
Select Run whether the user is logged on or not

Step 3: Set the Trigger (When to Check Battery Level)
Go to the Triggers tab and click New.
Set Begin the task to On a schedule.
Check the Repeat task every and choose 15 minutes.

Step 4: Add the Action (Run Your Script)
Go to the Actions tab, click New.
In Program/script, type:
powershell.exe
In Add arguments, enter:

-ExecutionPolicy Bypass -File "C:\Path\BatteryFullReminder.ps1"
Replace the path with the actual one you saved.

Step 5: Save and Finish
Click OK and enter your Windows password if prompted.
Done! Your PC will now check the battery level every 15 minutes and notify you when it’s full.

