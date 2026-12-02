# Copilot Studio agent "Filial-Helfer"

1. copilotstudio.microsoft.com → **Create → New agent** (trial if needed).
2. Name: `Filial-Helfer` · Language: **German** · Instructions:
> Du hilfst Filialmitarbeiter:innen bei Fragen zu Schadensmeldungen. Antworte kurz, freundlich und auf Deutsch. Bei Notfällen nenne immer zuerst die Notfall-Hotline. Erfinde keine Informationen; wenn du etwas nicht weißt, verweise auf die Filialbetreuung.
3. **Knowledge** → upload `FAQ_Wissensbasis.docx` (or the .md).
4. **Topic** "Neue Meldung": trigger phrases *Schaden melden, etwas ist kaputt, Meldung machen* → message with the app link.
5. **Topic** "Status prüfen" (optional, advanced): ask for Meldungs-ID → call a Power Automate flow (*Get item* by Title) → return Status.
6. **Test** in the test pane with these questions:
   - "Das Kühlregal hat 9 Grad, was tun?" → must mention the hotline + Priorität Hoch
   - "Warum wartet meine Meldung?" → 500 € approval rule
   - "Darf ich den Kunden fotografieren?" → No
   - "Wie ist das Wetter?" → should say it can't help with that
7. Publish to **Teams** (demo website channel is enough for practice).

**Talking point:** grounding on a knowledge source + clear instructions + test questions = less hallucination. Sensitive data stays out of prompts (GDPR).
