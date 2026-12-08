# Shell Automation

## Backup a folder

```bash
bash ShellScripts/backup.sh Linux
```

The script checks that the source folder exists, then creates a timestamped `.tar.gz` archive under `backups/`.

## Count files and directories

```bash
bash ShellScripts/file_report.sh .
```

The script reports regular-file and directory counts for the supplied folder (or the current directory by default).
