## Creating an OU via powershell 

- We use the New-ADOrganizationalUnit, the parameters are name, and the domain path, I have used the command: New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=annabel,DC=local"
## Deleting and OU via powershell (and any issues) 

We use the command Remove-ADOrganizationalUnit, the parameters are Identity and Confirm, I have used the command: Remove-ADOrganizationalUnit -Identity "OU=TEST OU,DC=annabel,DC=local" -Confirm, issues may arise when we protect the OU from accidental deletion, then we must use powershell to make it deletable. In my case the command would be Get-ADOrganizationalUnit -identity "OU=TEST OU,DC=annabel,DC=local" | Set-ADObject -ProtectedFromAccidentalDeletion:$false -PassThru<br>

## Moving items to a new OU (via powershell or gui) 

We use the Move-ADObject command, the parameters are Identity and target path, for moving the computer I have used the command: 
Move-ADObject -Identity "CN=wks01-annabel,OU=TEST OU,DC=annabel,DC=local" -TargetPath "OU=Software Deploy,DC=annabel,DC=local"

## Searching the event log using powershell 
We use the Get-EventLog command, the parameters are LogName (which type of logs we want, e.g. System, Application...), and message, I have used the command: Get-EventLog -LogName System -Message "The install of*"