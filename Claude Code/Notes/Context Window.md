A context window is the amount of information (in tokens) that a model in Claude Code can see and remember at one time while generating a response.
Think of it as the **model's working memory.**

- Claude code has a context window of 200k - 1M tokens
- Each new session start with a fresh context window
- Tokens are consumed by both your requests and Claude's replies
- Claude's replies consume roughly 6x more tokens than your messages.
- Every requests send the entire conversation history from scratch
- That's why it is always advisable to use a fresh session while developing each feature. Rather than using the single session to develop all features.
- This practice will reduce the token consumption drastically.

#### The following diagram illustrates how LLM chat context accumulates over multi-turn conversations and why long chat sessions become exponentially more expensive than expected.

**The Mechanism: Resending History**
- Large language models are stateless; they do not "remember" previous messages on their own.
- To maintain context, every new request must re-send the entire conversation history along with the new prompt.
- Let say each turn adds 200 tokens (100 for your message + 100 for the model's reply). Turn 1 processes 200 tokens, Turn 2 processes 400 tokens, and by Turn 10, a single request processes 2,000 tokens.

**Triangular vs. Linear Token Growth**

- **Expected (Linear):** A common misconception is that a 10-turn conversation costs $10 \times 200 = 2{,}000$ tokens total.
- **Actual (Triangular):** Because history accumulates, the total tokens billed across the entire session is the sum of the series: (Arithmetic Progression)
  $$\text{Total} = \frac{n(n + 1)}{2} \times 200$$

- For 10 turns, the total is $\frac{10 \times 11}{2} \times 200 = 11{,}000\text{ tokens}$—making it **$5.5\times$ more expensive** than the linear assumption.

**One Long Session vs. Fresh Sessions**

**Financial benefit** of starting fresh conversations for separate tasks or coding features:
- **One 40-turn session:** Accumulates $\frac{40 \times 41}{2} = 820\text{ units}$.
- **Four 10-turn sessions:** Accumulates $4 \times \left(\frac{10 \times 11}{2}\right) = 4 \times 55 = 220\text{ units}$.
   
Starting a new session for each discrete task cuts total token usage by nearly **$4\times$** while keeping the model's context window focused and uncluttered by outdated instructions.

![[Pasted image 20260916131113.png]]

![[Pasted image 20260916131214.png]]

![[Pasted image 20260916131306.png]]


![[Pasted image 20260916131418.png]]



# Sub-Agents

Subagents get their own isolated context window completely separate from the main session.
Subagents return only a summary to the main context - not their full working history
Use Subagents for Isolated or Exploratory Work.
Subagents are very efficient way to handle Context window judiciously.


## What is the Actual Context Window User get
- If it claims 200K tokens for a model. Actually user can use only ~150K tokens.
- Around 50k Tokens will be used by - 
	- **System Prompt** ~ 6k fixed (Claude engineer written some prompt like how Claude should behave)
	- **Tool Schemas** ~ 8k fixed (CLaude is an agent, and capable of using some tools. Those tools schema consume some tokens)
	- CLAUDE.md - tiny but persistent (Project definition and structure, defined by users)
	- Conversation history ~ 45% in long sessions
	- Tools Read
	- Auto-Compact - 33K
	![[Pasted image 20260916135504.png]]

Same information, reframed as a budget ledger instead of a labelled bar — the strip at the top is the original diagram compressed into four zones, and each row below itemises who spends what.

The details worth keeping in mind behind the short labels:

- **Conversation history** is around 45% of a long session, and Claude's own replies — not your prompts — are the main culprit. Every one of them is re-sent on every subsequent request.
- **Tool results** are the sneakiest source of bloat. **A single `cat`** of a large file or **an unfiltered `grep`** can dump thousands of tokens that then ride along for the rest of the session.
- **The autocompact buffer** is the one people miss: roughly 33k is reserved and never usable. It's why compaction kicks in well before you feel like you've hit 200k.
- **Fixed overhead** (system prompt, tool schemas, skills, CLAUDE.md) is about 21k before you type a word, and it scales with **how many tools and MCP servers** you leave switched on.

Subtract the reserved buffer and the fixed overhead and only about 146k of the nominal 200k is ever yours — which is why the two coral rows are the only ones you can meaningfully control.
![[Pasted image 20260916135708.png]]
## Why Context Window Matters
- It affects cost
- It shapes how you should structure your workflow
- Response quality degrades as context fills up

## What happens when for some reason our context window grow
- Quality degrade
- Auto-compaction Triggers, when context window filled around ~ 75-92%
- Auto-compaction - Create a summary of the discussion and store the summary in 33K token size.
- Conversation history becomes free, and you can continue conversation.
- This gets repeated till 33K size get full.
- Repeated Compaction causes corruption
- Once 33K gets full, Claude does not allow to continue conversation in the same session.
- Hard Stop

## What user can do when context window get full
- run slash command - **/compact**
- It does the same what auto-compact does.
- It is always advisible to trigger /compact rather then relying on Claude to trigger auto-compaction.
- As claude can trigger it at any point. even if some task is going on. 
- And remember every compaction bear some loss. So whenever a task completed and conversation grown big, user should trigger /compact
- Use **.claudeignore** to Keep Irrelevant Files Out from context window.
