Cohmetrix notes

### 2/28/24 MAC OS version troubleshooting  

Issue: error message like below
```
Coh-Metrix Core CLI Build 3
University of Memphis: Institute for Intelligent Systems
Error Checking for Updates.
This is not the latest version of Coh-Metrix Core. Please update to the latest version.
Unhandled exception. System.IO.IOException: Read-only file system : '/CohMetrixCore'
   at System.IO.FileSystem.CreateDirectory(String fullPath)
   at System.IO.Directory.CreateDirectory(String path)
   at CohMetrixCoreCLI.Program.Main(String[] args) in /Users/jrhaner/Desktop/workspace/CohMetrixCore/CohMetrixCoreCLI/Program.cs:line 79
zsh: abort      
```
Solution:  
1. check and make sure ` ~/.local/share/CohMetrixCore/data` exists  
` [ -d ~/.local/share/CohMetrixCore/data ] && echo "Exists" || echo "Does not exist"
`

2. if not, make the following directory:  
`mkdir -p ~/.local/share/CohMetrixCore/data`  
