# ********************************************* 
# ScriptName: Get-myFreeSpace.ps1 
# 
# Description: Script to get the free disk space 
#            : on a remote computer and display it usefully 
# 
# ModHist: 26/11/2014 - Initial, Charlie 
#        : 
# 
# 
# ********************************************* 
[CmdletBinding()] 
Param ([Parameter(Mandatory=$False,Position=0)] 
         [String[]]$ComputerName = "Server1") 
Write-Host "" 
ForEach ( $Name in $ComputerName ) { 
   Write-Host "Disk Utilization for server $Name is: " 
   Get-WmiObject  -ComputerName $Name -Class Win32_Volume ` 
      | Format-Table  -auto ` 
         @{Label="Drive";` 
            Expression={$_.DriveLetter};` 
            Align="Right"},` 
         @{Label="Free(GB)";` 
            Expression={"{0:N0}" -f ($_.FreeSpace/1GB)};` 
            Align="Right"},` 
         @{Label="% Free";` 
            Expression={"{0:P0}" -f ($_.FreeSpace / $_.Capacity)};` 
            Align="Right"},` 
         @{Label="Size(GB)";` 
            Expression={"{0:N0}" -f ($_.Capacity / 1GB)};` 
            Align="Right"},` 
         @{Label="Volume Label";` 
            Expression={$_.Label};` 
            Width=25} 
}