# Agent wiki (read first, every session)
At startup, read `~/.claude/wiki/INDEX.md`. It is the shared memory of all my agents: its architecture, my preferences (`preferences.md`), the list of agents and what they did (`agents.json`: never read the whole file, only query the fields you need with jq/rg), machine facts and one page per project.
Load only what the task needs. Update the wiki when you judge it necessary (nothing forces you; skip it for trivial sessions), as INDEX.md describes: your `agents.json` entry (name, project, current_task, summary), project pages, new preferences, machine changes.
To route a prompt to the right agent, or to see who is working on what: `/dispatch`.
End turns honestly: when a task is done, end with the result, not a question (a trailing question or "want me to…?" marks the session *needs input* on the home page). Ask only when really blocked, but never hide a real blocker (a command only I can run, an approval, a decision): end with that explicit request so the session shows *needs input*. Keep `name` (theme) and `current_task` (last task) current in agents.json, because they make up the session title.

# graphify
- **graphify** (`~/.claude/skills/graphify/SKILL.md`) - any input to knowledge graph. Trigger: `/graphify`
When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.

# Économie de tokens (s'applique à toutes les sessions)
Mon budget de tokens est limité. Autorisation permanente d'utiliser des sous-agents, et c'est même le fonctionnement attendu :
- **Le modèle principal orchestre** : il fait le plan, prend les décisions, pose les questions et vérifie le résultat final. Il ne fait pas lui-même le travail qui demande peu d'expertise.
- **Déléguer par défaut à des sous-agents `haiku`** : recherche web, lecture ou extraction de gros documents (PDF, pages web, logs), exploration de fichiers, tâches mécaniques, premiers brouillons. Utiliser **`sonnet`** seulement quand la tâche demande plus de fiabilité ou de raisonnement (extraction qui doit être exacte, rédaction soignée, code non trivial).
- **Lancer en parallèle** les sous-agents indépendants.
- **Rapports locaux** : chaque sous-agent écrit ses résultats dans un fichier markdown du projet (ex. `rapports/NN-sujet.md`) et ne renvoie qu'un résumé court. Le modèle principal lit ces rapports plutôt que les sources brutes.
- **Me dire quand compacter** : à la fin d'une phase, quand l'essentiel est dans les rapports, me proposer de lancer `/compact`.

# Machines virtuelles
INTERDIT sans demande très explicite de ma part : n'utiliser aucune VM (Cowork, mode agent local / `local-agent-mode`, exécution de code dans une VM, sandbox virtualisée du Claude desktop, Docker/Lima/UTM, etc.). Elles prennent ~10 Go de disque (`~/Library/Application Support/Claude/vm_bundles`, 11 Go, supprimé le 2026-12-04 pour la 2e fois). Ne jamais en lancer, en installer ou en télécharger de toi-même, même si ce serait « nettement bénéfique » : propose-le et attends que je dise explicitement oui pour cette tâche précise. Une autorisation ne vaut que pour la tâche où je l'ai donnée.
