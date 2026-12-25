# Audit de l'ascendance des checkpoints

Comparaison GitHub checkpoint...main. Ahead désigne les commits propres à main, behind les commits propres au checkpoint. Si behind vaut zéro, le checkpoint est ancêtre de main : aucune récupération de commit exclusif nécessaire. Les différences historiques ne sont pas automatiquement des régressions.

| Branche | Statut | Main en avance | Checkpoint en avance | Base commune |
|---|---|---:|---:|---|
| codex/echos-extension-boss-checkpoint-20261125 | diverged | 23 | 3 | 8d274a015e0edf314a853630031d5eb507354811 |
| codex/echos-extension-docs-checkpoint-20261125 | diverged | 23 | 2 | 8d274a015e0edf314a853630031d5eb507354811 |
| codex/echos-extension-dojo-checkpoint-20261125 | diverged | 23 | 3 | 8d274a015e0edf314a853630031d5eb507354811 |

Aucune fusion ni suppression effectuée. Les éventuelles régressions fonctionnelles doivent être testées séparément.
