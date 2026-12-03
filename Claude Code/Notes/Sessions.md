A session is one conversation with Claude Code - everything from when you run claude to when you type **/exit**

It has a **unique ID**, captures the full message history, all files reads, all tools results, and the current working directory.

Sessions are saved automatically to **~/.claude/projects/** and can be resumed at any time, even after closing the terminal.

### Good Practices
- One session = one task
- Name your session immediately
- Commit frequently within a session
- Use /btw for quick questions (will not be part of session conversation history)
- Export a session before a big refactor
	- /export file_name.md
	- The entire conversation history will get stored in file_name.md in your project directory
	- Though Claude also keep a record of coversation history.
	- Pros - During refactoring time you can provide this file as context to make changes.
- Keep track of token usage during the session
	- /usage
- In case you hit the token limit can purchase few tokens instead of waiting for tokens reset
	- /extra-usage
- /stats command
- /insights - tells how to you can improve the utilisation of Claude.
- /config - Change CLaude config
- /permissions - Can allow or deny access to tools
- /theme - change theme of CLaude terminal
-
Reference
[Open HTML File](slash_commands.html)




