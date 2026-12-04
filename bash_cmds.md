### Show which files content are changed in the source directory that will get copied (Dry Run - Not coping anything. Just for user review)

```Shell
❯ rsync -avhnc --exclude='.obsidian/' --exclude='.DS_Store' --itemize-changes ~/Documents/Obsidian\ Vault/ . | grep '^>f'
```

### Copy only those files whose contents are changed in the source directory

```Shell
❯ rsync -avhc --exclude='.obsidian/' --exclude='.DS_Store' --itemize-changes ~/Documents/Obsidian\ Vault/ .
```
