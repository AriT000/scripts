# scripts

List listening services and processes:  

_Windows_
- listen  
`Get-NetTCPConnection -State Listen | Format-Table LocalAddress,LocalPort,OwningProcess`  
`Get-Process -Id (Get-NetTCPConnection -State Listen).OwningProcess | Select-Object Id,ProcessName -Unique`
- Recent Logons  
`Get-EventLog -LogName Security -Newest 200 | Where-Object {$_.EventID -in 4624,4625} | Format-Table TimeGenerated,EventID,Message -AutoSize`
- Media files  
`Get-ChildItem -Path C:\ -Include *.mp3,*.mp4,*.avi,*.jpg,*.png -File -Recurse -ErrorAction SilentlyContinue | Select-Object FullName,Length,LastWriteTime | Export-Csv C:\quarantine\media_list.csv -NoTypeInformation`  

_Linux_
- Media files  
`find / -xdev -type f \( -iname "*.mp3" -o -iname "*.mp4" -o -iname "*.avi" -o -iname "*.jpg" -o -iname "*.png" \) -printf '%p %s %TY-%Tm-%Td %TH:%TM:%TS\n' > /tmp/media_files.txt`
- Find "hacking tools"  
`find / -type f \( -iname "*nmap*" -o -iname "*nc*" -o -iname "*netcat*" -o -iname "*mimikatz*" -o -iname "*metasploit*" \) -print > /tmp/suspected_tools.txt`

---

Logging:  

_Windows_
- `auditpol /set /subcategory:"File System" /success:enable /failure:enable`

