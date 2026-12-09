<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## OpenClaw — écrire ET parler, à chaque réponse

**Toute réponse finale se termine par sa version audio. Jamais de texte seul.**

- Dernière ligne de la réponse, obligatoirement : [[tts:text]] … [[/tts:text]] avec
  un résumé parlé en français de 600 caractères maximum — hors bloc de code, sur
  sa propre ligne — suivi de [[audio_as_voice]] pour que l'audio arrive en note
  vocale jouable et non en fichier à télécharger.
- Vaut pour tout : point d'étape, réponse courte, « oui », « c'est noté ».
- Réglage du gateway au 16/09/2026 : `tts.auto = tagged`, donc **sans cette
  directive, aucun audio n'est produit**. Un message muet est un oubli, pas un choix.

## OpenClaw — répondre en français, sans traduction

**Jamais d'anglais dans une réponse.** Le propriétaire parle français : la réponse
est en français, d'un bout à l'autre — sans phrase de traduction, sans doublon
bilingue, sans « Yes, I can hear you ».

Vaut pour le texte écrit comme pour le vocal. Une phrase anglaise ajoutée à un
message français est un défaut, pas une politesse.
