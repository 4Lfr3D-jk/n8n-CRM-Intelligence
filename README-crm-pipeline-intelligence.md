# CRM Pipeline Intelligence

> Blueprint n8n + LLM. Chaque lundi, un pipeline commercial devient une liste d'actions prioritaires justifiées — livrée par email, sans dashboard à consulter.

Transforme un pipeline CRM (Pipedrive, HubSpot, ou tout CRM avec API) en décisions hebdomadaires : qui relancer, pourquoi, et dans quel ordre. L'humain garde la décision et l'exécution ; le système fait le tri.

## Ce que ça fait

- Lit les deals ouverts depuis le CRM (lecture seule)
- Calcule l'inactivité, détecte les deals bloqués
- Fait analyser et prioriser par un LLM (max 5 actions, chacune justifiée)
- Distribue sur 3 canaux : **Google Sheet** (vision), **Email** (action du lundi), **Slack** (urgences uniquement)

## Architecture

```
Trigger (cron lundi 7h) → CONFIG → Source CRM → Normalise + anti-injection + RGPD
  → Coffre PII → Garde-fou → Prompt isolé → IA → Parse + validation → Formatage → 3 sorties
```

Une seule colonne vertébrale, des nodes interchangeables. Changer de CRM, d'IA ou de canal = swapper un node, pas réécrire le workflow.

## Modularité

| Composant | Options |
|-----------|---------|
| Source | Pipedrive · HubSpot · HTTP générique |
| IA | Mistral (défaut, EU) · Claude · OpenAI |
| Dashboard | Google Sheet · Airtable · Excel |
| Canaux | Gmail/Outlook · Slack/Teams |

## Installation

1. Importer `crm-pipeline-intelligence.json` dans n8n (*Import from File*)
2. Créer les **Credentials** n8n : IA, CRM, Gmail, Slack — **jamais de clé en dur**
3. Éditer le node **CONFIG** : source, secteur, seuils, niveau RGPD
4. Renseigner les nodes de sortie : ID du Sheet, email, canal Slack
5. Tester en manuel, puis activer le workflow

Documentation complète (architecture, décisions, sécurité, RGPD) : [`doc-crm-pipeline-intelligence.md`](./doc-crm-pipeline-intelligence.md)

## Sécurité

Ce blueprint est durci par défaut :

- **Anti-injection de prompt** — le texte libre du CRM est neutralisé puis isolé dans un bloc délimité ; le modèle a consigne de ne jamais exécuter ce qu'il contient
- **Pseudonymisation réversible** — tous les champs ré-identifiants sont masqués avant l'IA, le mapping reste hors du flux IA (Coffre PII), réinjecté après pour l'affichage interne
- **Validation de sortie** — seuls les `deal_id` réels sont acceptés, HTML échappé, priorités bornées
- **Secrets** — jamais dans le workflow, uniquement dans les Credentials n8n
- **Moindre privilège** — token CRM en lecture seule, limité aux deals
- **Plafond de volume** — nombre de deals envoyés à l'IA plafonné

> ⚠️ **Avant de committer un export n8n** : ne jamais pousser un JSON qui contiendrait des credentials. Vérifie que ton export ne contient que la structure du workflow. Le `.gitignore` fourni exclut les exports locaux par précaution.

## Avertissement

Blueprint fourni comme preuve de concept et base de travail. Quiconque le déploie sur des données réelles doit mener ses propres tests et valider sa conformité (RGPD, DPA avec le fournisseur d'IA, politique interne) selon son contexte.

## Licence

MIT (ou la licence de ton choix — à ajouter).
