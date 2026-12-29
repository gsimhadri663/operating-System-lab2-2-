# Operating Systems Lab: Experiment 02(2)

## Linux Process Management and Shell Scripting

**Name:** Gadugu Simhadri  
**Roll No:** 25MVCSER0382  
**Year & Semester:** II-II  
**Section:** B  
**College:** Malla Reddy Technical Campus, Department of CSE

## Aim

To practise process management commands and write a shell script for file management.

## Commands

| Command | Purpose |
|---|---|
| `ps` | Show processes in the current terminal |
| `ps -ef` | Show all processes with details |
| `top` | Monitor processes live |
| `jobs` | List background and stopped jobs |
| `sleep 300 &` | Run a 300-second task in the background |
| `fg` | Bring a job to the foreground |
| `kill PID` | End a process using its ID |

## Shell Script: filemanage.sh

```bash
#!/bin/bash
echo "File Management Script"
folder="MyFiles"
if [ ! -d "$folder" ]; then
  mkdir "$folder"
  echo "Folder created"
else
  echo "Folder already exists"
fi
for i in 1 2 3 4 5
do
  touch "$folder/file$i.txt"
done
echo "Files created successfully"
ls "$folder"
```

## How to Run

```bash
chmod +x filemanage.sh
./filemanage.sh
```

## Result

The process management commands and the file management script were executed successfully.
