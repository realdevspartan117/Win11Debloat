# Win11Debloat
Windows 11 debloat and privacy hardening template for gamers and I.T environments. Tested on the latest Windows 11 releases, removes common bloatware while preserving gaming functionality where appropriate. Disables Copilot and Recall, prevents reinstallation via Windows Updates, and is customizable for individual environments. 
For I.T Enterprise if want to keep Microsoft Teams, you can make the changes in the Win11Debloat.ps1.

Windows 11 De-Bloat (Startup Remediation)

This package removes Copilot, Recall, and common Windows 11 bloatware.
It re-applies at startup to prevent Windows Updates from restoring removed components.

Files:
- Win11Debloat.ps1
- Win11DebloatStartup.cmd
- README.txt

Install Location:
C:\ProgramData\Win11Debloat

Run Instructions:
1. Copy folder to C:\ProgramData\Win11Debloat
2. (Optional) Create a scheduled task to run Win11DebloatStartup.cmd at startup as SYSTEM

Admin can opt out by removing the task or deleting the folder.

<img width="180" height="81" alt="Screenshot 2026-01-22 032224" src="https://github.com/user-attachments/assets/e51cd2ed-aa2a-4749-ac57-3b398811eae0" />
<img width="163" height="33" alt="Screenshot 2026-01-22 032218" src="https://github.com/user-attachments/assets/01d724d4-0a6c-492e-a3e8-471d7b6dc3e4" />
<img width="625" height="381" alt="Screenshot 2026-01-22 032133" src="https://github.com/user-attachments/assets/53d545e3-e9b0-4e54-b3b5-6ab3d91b94b1" />
