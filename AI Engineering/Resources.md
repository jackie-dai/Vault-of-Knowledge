
AGENTS.md and /docs

https://openai.com/index/harness-engineering/
- using AGENTS.md as a table of contents
- /docs to contain smaller specs for each case


[Long Horizon Tasks with Codex](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex?utm_source=chatgpt.com)
Built a design application on one prompt that ran for 25 hours. It used a loop that iterated through defined milestones and followed the guidelines specified in /docs

/docs
- DOCUMENTATION.md
	- audit log for agent to update each call
	- describes whats done and whats next
	- decisions made
	- how to run + demo
	- known issues + follow up
- IMPLEMENT.md
	- steps to execute a fix or new feature
- PLANS.md
	- milestones

The industry is shifting away from prompting, it is going into loop engineering and graph engineering.
### Loop Engineering
When an agent runs through a loop to complete a task. 
For example,
1. Discover
2. Plan
3. Implement
4. Verify
5. Fix
6. Repeat until condition is met

Source: https://www.aibuilderclub.com/blog/loop-engineering-guide-2026

### Graph Engineering
Orchestrate multiple agents to work together
![[Pasted image 20261218033926.png]]
Nodes: A type of agent with one purpose
Edges: Handing off the work from one node/agent to another
Sharing Data: the output and input that needs to travel along the edge from one node to another

Source: https://www.aibuilderclub.com/blog/graph-engineering-guide-2026


[How to use goals in codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)

Misc
https://developers.openai.com/blog/how-i-stay-in-the-flow-with-ultrafast
https://developers.openai.com/blog/building-afterlight-with-astra

https://cloud.google.com/blog/topics/developers-practitioners/production-ready-ai-with-google-cloud-learning-path