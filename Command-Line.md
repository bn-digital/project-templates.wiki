## Windows Powershell Cheatsheet'

### Start new session
- `[Win]+[R]` - `powershell` or
- `[Win]+[R]` - `pwsh` if you have [PowerShell 7](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell?view=powershell-7.1) installed

### List env variables
```powershell
Get-ChildItem Env:
```

### Get env variable

```powershell
Get-Variable -ValueOnly <ENV-VAR-NAME>
```
You can use `gv` alias insteadof `Get-Variable`

### Set env variable
```powershell
Set-Item Env:<ENV-VAR-NAME> <ENV-VAR-VALUE>
```

### Check open process & port
```powershell
Get-Process -Id (Get-NetTCPConnection -LocalPort YourPortNumberHere).OwningProcess
```