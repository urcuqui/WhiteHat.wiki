There are 3 main ways of accessing event logs within a Windows system

+ Event Viewer (GUI-based application)
+ Wevtutil.exe (command-line tool) -> "enables you to retrieve information about event logs and publishers. You can also use this command to install and uninstall event manifests, to run queries, and to export, archive, and clear logs."
+ Get-WinEvent (PowerShell cmdlet) gets data from event logs 
  + `Get-WinEvent -LogName Application | Where-Object { $_.ProviderName -Match 'WLMS' }`
  + one recommendation is to use filters [Link](https://docs.microsoft.com/en-us/powershell/scripting/samples/Creating-Get-WinEvent-queries-with-FilterHashtable?view=powershell-7.1)
  + `Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-PowerShell/Operational'; ID=4104} | Select-Object -Property Message | Select-String -Pattern 'SecureString'` 

Some documentation of Event Viewer can be found [here](https://docs.microsoft.com/en-us/windows/win32/eventlog/event-types)

We can use tools that are available for filtering events, these are:

+ **XPath** queries can be used using wevtutil.exe or Get-WinEvent