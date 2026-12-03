##### Vibe Coding
It is a modern style of programming where instead of carefully planning everything upfront, you build s/w by interacting with an AI assistant in a fast conversational, and experimental way.

Problem with Vibe coding
- not much control on coding
- you get code fast, but it may not be the right code. You end up in a loop of corrections and patches.

**Example** : Prompt - build a user auth system

Agent has multiple questions, after receiving the above prompt -
- Which framework to use?
- JWT or sessions?
- What are the password rules?
- What happens on a 3 failed attempts?

In such cases agents takes lots of decision on user's behalf and develop the application. Then user realised it require changes. and subsequent prompt fix those. Sometime it become frustrating to develop the application in multiple iterations.

##### SDD
SDD is a s/w development approach where a dedicated specification document is written before any code is written. The spec acts as the single source of truth for what the system should do, and all development flows from it.

What should contain in SDD
- Problem statement
- Functional Requirements
- API contracts (inputs, outputs, data shapes)
- Constraints
- Edge cases and error handling
- Acceptance criteria
 
**Reference:** 
Spec - [[Chat History - Spec (SDD)]]
Design - [[Chat History - Technical Design]]
Tasks - [[Chat History - Tasks]]

> [!note] SDD Workflow
> Spec -> Review -> Design -> Review -> Tasks -> Build -> Validate


| Aspect                  | Vibe Coding                                                                        | Spec-Driven Development (SDD)                                                              |
| ----------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Starting Point          | A feeling, rough idea, or high-level prompt.                                       | A clearly defined, written specification.                                                  |
| Requirements Definition | AI infers requirements based on prompts and context.                               | Requirements are explicitly defined upfront by the developer or team.                      |
| Control                 | Low: AI primarily drives implementation decisions.                                 | High: The developer controls requirements, design, and expected behavior.                  |
| Speed to First Result   | Very fast, as coding begins immediately.                                           | Slower initially due to specification preparation, but potentially faster overall.         |
| Code Quality            | Can be unpredictable, depending on AI-generated implementation.                    | More consistent, structured, and traceable when specifications are well-defined.           |
| Best Suited For         | Prototypes, experimentation, proof of concepts (PoCs), and personal projects.      | Production applications, enterprise systems, team collaboration, and complex applications. |
| Failure Mode            | Risk of spaghetti code, hidden assumptions, and poorly understood implementations. | Risk of over-specification, rigidity, and additional effort when requirements change.      |
| Debugging Approach      | Typically asks AI to identify and fix issues iteratively.                          | Compares implementation against specifications to identify deviations and defects.         |
| Code Understanding      | Developers may rely heavily on AI without fully understanding the generated code.  | Developers are expected to understand the specifications and validate the implementation.  |
|                         |                                                                                    |                                                                                            |
## Good Practices to use Claude Code Planning

- For **\plan** mode use Opus (high end model)
- **Extended Thinking** - During plan mode turned on Extended Thinking (from **/config** - turned on). In extended thinking Claude first do the reasoning, write it's internal thoughts in scratchpad before generating the final output. So it will improved the plan quality.
- **Effort Level -**  Effort level restrict the Claude regarding how long they can think and write their thoughts in scratchpad. As these are very costly affair. We need to restrict this as well. There are 4 levels - 
	- Low
	- Medium 
	- High
	- Max - Mainly comes with Opus. Unlimited tokens
	Generally Medium/High is good enough. 
	How to do the setup? 
	**/level**
	
- Ultraplan