## Claude Code Planning - Good Practices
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
	
- **Ultraplan** - You can consider it as the superior version of Plan mode. If you are happy with the plan getting generated for a complex project. In that case you can trigger **/ultraplan**. As plan created in the local machine the ultraplan gets generated in the cloud.Anthropic creates a container with Opus 4.6. You can edit the plan in the cloud. Once satisfied can download the plan to local machine.
- 