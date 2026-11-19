[[ 🇬🇧 English | 13_agent_en ]] | [[ 🇮🇹 Italiano | 13_agent_it ]] | [[ 🇪🇸 Español | 13_agent_es ]]

---

# 🤖 14. Agente Autónomo y Sandbox

Hecos está equipado con un motor de razonamiento avanzado que le permite operar como un Agente autónomo.

- **Ciclo de Agente**: Hecos puede planificar y ejecutar tareas complejas dividiéndolas en subobjetivos, llamando a plugins y herramientas en sucesión.
- **Sandbox AST**: Cada vez que la IA genera código (Python, algoritmos, lógica), este se ejecuta en un "vivero" protegido (Sandbox AST). Esto evita la ejecución de comandos peligrosos para el sistema operativo.
- **Herramientas Automáticas**: El Agente puede usar la calculadora, gestionar archivos y buscar información sin la intervención constante del usuario.
- **Multimodal Action Plans y Checkpointing (`AgentResume`)**: Los planes multipaso (software, sesiones `IMAGE_GEN`, investigación, itinerarios) persisten el avance de cada paso (`ACTION_PLANS__*`), checkpoints por iteración y copias Markdown automáticas en `hecos/media/action_plans/`, permitiendo reanudar limpiamente tras cualquier interrupción — véase [[📋 30. Multimodal Action Plans & Progression|29_action_plans_es]].
