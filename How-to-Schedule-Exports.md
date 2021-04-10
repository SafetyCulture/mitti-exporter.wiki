# Windows
On Windows, the easiest way to schedule your exports is to use the built-in Windows Scheduler. These instructions are based on Windows 10 but you should be able to adapt them to previous versions. These instructions are assuming you've already configured the tool and have a properly set up config file in a folder alongside the exporter. If you haven't set up the tool yet, go back and do that first. 

1. Click Start and search for "Scheduler". Select "Task Scheduler"
2. Click "Create Basic Task" over on the right hand side
3. Give your task a useful name, e.g. "iAuditor Exporter Schedule"
4. Click next and set your trigger - I've used Daily here but you can configure it to run whenever you'd like.
5. Click next, scheduler may give you additional options around when the task should run, configure it as you need.
6. Click next again and select "Start a program"
7. Click "Browse" and navigate to the folder where you configured the tool. Select "iauditor-exporter.exe"
8. In "Add Arguments" type the format you want to export. I'm using CSV so I've entered csv (so the command it runs would be iauditor-exporter.exe csv). If you're exporting to SQL, use 'sql'. 
9. In "Start In" you need to paste in the full path to the folder containing iauditor-exporter.exe. Easiest thing to do is just copy it from the path 
10. Click next and review your settings. Press Finish
11. Test it out by clicking "Run" down the bottom right

# Mac OS/Linux
We recommend using cron to schedule on these systems. 
