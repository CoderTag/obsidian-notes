Auto memory is a persistent directory where CLaude records learnings, patterns, and insights as it works.

When Claude discovers something about your project ("oh, this application uses INR instead of USD"), it saves that to auto-memory (MEMORY.md**). Next session, it already knows. No more repeating yourself.

From the next session along with CLAUDE.md, MEMORY.md file also gets loaded.


> [!note] MEMORY.md
> It lives in ~/.claude/projects/project-name/memory/MEMORY.md

During a new session of the project the entire MEMORY.md file does not get loaded. Only top 200 lines get loaded automatically.

To review or edit what Claude has saved, run **/memory** during any session.

##### Can user create auto memory?

Yes. At the end of claude session, one need to instruct claude like -
- based on our discussion put important information in your memory.
- update your memory files - we use INR not USD



 