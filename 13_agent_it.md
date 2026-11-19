[[ 🇬🇧 English | 13_agent_en ]] | [[ 🇮🇹 Italiano | 13_agent_it ]] | [[ 🇪🇸 Español | 13_agent_es ]]

---

# 🤖 14. Agente Autonomo e Sandbox

Hecos è dotato di un motore di ragionamento avanzato che gli permette di operare come un Agente autonomo.

- **Ciclo Agente**: Hecos può pianificare ed eseguire compiti complessi suddividendoli in sotto-obiettivi, richiamando plugin e strumenti in successione.
- **AST Sandbox**: Ogni volta che l'IA genera codice (Python, algoritmi, logica), questo viene eseguito in una "vivaia" protetta (Sandbox AST). Questo impedisce l'esecuzione di comandi pericolosi per il sistema operativo.
- **Strumenti Automatici**: L'Agente può usare la calcolatrice, gestire file e cercare informazioni senza l'intervento costante dell'utente.
- **Multimodal Action Plans & Checkpointing (`AgentResume`)**: I piani multi-step (codice, shooting con `IMAGE_GEN`, ricerche, itinerari) salvano ogni avanzamento degli step (`ACTION_PLANS__*`) insieme ai checkpoint di iterazione (`hecos/data/agent_checkpoints`) e alle copie automatiche Markdown in `hecos/media/action_plans/`. In caso di timeout, stop o riavvio, Hecos permette di riprendere esattamente dagli step mancanti — vedi [[📋 30. Multimodal Action Plans & Progression|29_action_plans_it]].
