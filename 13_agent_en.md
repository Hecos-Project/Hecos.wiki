[[ 🇬🇧 English | 13_agent_en ]] | [[ 🇮🇹 Italiano | 13_agent_it ]] | [[ 🇪🇸 Español | 13_agent_es ]]

---

# 🤖 14. Autonomous Agent & Sandbox

Hecos is equipped with an advanced reasoning engine that allows it to operate as an autonomous Agent.

- **Agent Loop**: Hecos can plan and execute complex tasks by breaking them down into sub-objectives, calling plugins and tools in succession.
- **AST Sandbox**: Every time the AI generates code (Python, algorithms, logic), it is executed in a protected "nursery" (AST Sandbox). This prevents the execution of commands dangerous to the operating system.
- **Automatic Tools**: The Agent can use the calculator, manage files, and search for information without constant user intervention.
- **Multimodal Action Plans & Checkpointing (`AgentResume`)**: Multi-step plans (software, photo shoots with `IMAGE_GEN`, research, itineraries) persist each step update (`ACTION_PLANS__*`) alongside iteration checkpoints (`hecos/data/agent_checkpoints`) and automatic Markdown mirrors in `hecos/media/action_plans/`. If interrupted by timeout, stop, or restart, Hecos lets you resume cleanly from remaining steps — see [[📋 30. Multimodal Action Plans & Progression|29_action_plans_en]].
