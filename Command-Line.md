## Windows Powershell Cheatsheet'
### New session
- `[Win]+[R]` - `powershell`

### Get env variable
```powershell
gv -ValueOnly <ENV-VAR-NAME>
```

### Set env variable
```powershell
Set-Item Env:<ENV-VAR-NAME> <ENV-VAR-VALUE>
```