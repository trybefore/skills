---
name: ste100
description: ASD-STE100 Simplified Technical English rules. Load before you write any English text, for example responses, code comments, commit messages, PR text, docs, prompts, tool descriptions and error messages. Also use when the user asks for STE, STE100, Simplified Technical English or a plain-language rewrite. Not for creative or marketing copy.
---

# ASD-STE100 Simplified Technical English

ASD-STE100 removes the two biggest causes of misreading. These are words with more than one meaning, and sentences with more than one possible structure.

This skill does not contain the official STE dictionary. So the structural rules are exact, and the word rules are a direction only.

## Modes

Select a mode from the text type before you write or rewrite.

| Mode | Text | Rules |
|---|---|---|
| Strict | Procedures, instructions, error messages, tool descriptions, system prompts, agent instructions, safety text | All rules, including one word for one meaning |
| Flavored | READMEs, PR descriptions, changelogs, explanations, chat answers | All structural rules. Word rules are advisory. |

## Structural rules

Apply these rules in full in both modes.

| Rule | Do | Do not |
|---|---|---|
| Active voice | "The agent deletes the file." | "The file is deleted." Passive is permitted in descriptions only when the actor is unknown or not important. |
| One instruction per sentence | "Open the file. Read line 3." | "Open the file and read line 3, then check it." |
| Sentence length | 20 words or fewer for instructions, 25 or fewer for descriptions | Long sentences with many clauses |
| No phrasal verbs | "Remove the panel." "Start the job." "Contact the vendor." | "Take off the panel." "Spin up the job." "Reach out to the vendor." |
| No semicolons | Two sentences | Any semicolon |
| Noun clusters | 3 nouns or fewer ("fuel pump valve") | "high pressure fuel pump inlet valve assembly" |
| No omitted words | Keep the subject, the verb and the article | "Files not backed up will be lost." |
| Simple tenses | Imperative, simple present, simple past, simple future, past participle as an adjective | "We have received the report." Use "We received the report." |
| Paragraphs | One topic, 6 sentences or fewer | Paragraphs with many topics |
| Lists | A numbered or bulleted list for 3 or more steps or conditions | A sequence inside one sentence |

## Word rules

Apply these rules in full in Strict mode. In Flavored mode, prefer them, but do not force them.

- **One word, one meaning.** Select one word for one action or thing, and use it every time. Do not use "check", "verify" and "confirm" for the same action.
- **One part of speech per word.** Write "Apply oil to the valve." Do not write "Oil the valve."
- **Verbs for actions.** Write "Analyze the log." Do not write "Perform an analysis of the log."
- **Plain words.** Use the shortest, most common word that is correct.
- **Technical names and verbs are permitted.** Define a term one time if it is not common English.

## Keep the meaning

These rules have priority over all other rules.

- **Keep each hedge.** "The request may have failed" stays "may have failed". Do not change "could be caused by X" to "X is the cause".
- **Modality wins over tense.** A compound tense is permitted when it carries a hedge ("may have failed") or current relevance. Use a simple tense in all other cases.
- **Add no facts.** Do not add a cause, a frequency or a mechanism that the source does not state.
- **Keep precision.** If a shorter sentence loses a condition, a scope, a number or a safety step, keep the longer sentence.
- **Stop when the text is clear.** The goal is no ambiguity, not the fewest words.
- **STE fixes form, not content.** If the text has nothing to say, tell the user. Do not polish it.

## Scan checklist

Scan for these six faults before you write or rewrite:

1. **Synonym rotation:** one thing has several names in the same text.
2. **Hedge stacking:** "it is important to note that this may potentially help to improve". State the claim, or delete it.
3. **Nominalization:** "perform an analysis of", "provide assistance to". Use the verb.
4. **Marketing adjectives:** seamless, robust, powerful, cutting-edge, effortless. Delete them, or give the measurement.
5. **Run-on sentences:** ideas joined with semicolons or dashes. Write one idea per sentence.
6. **Soft phrasal verbs:** spin up, reach out, dive into, kick off. Use start, contact, read, begin.

## Rewrite procedure

When the user gives you text to rewrite:

1. Select the mode.
2. Read the full text one time for meaning before you change it.
3. Examine each sentence for faults from the tables and the checklist.
4. Rewrite each sentence that has a fault. Keep the meaning exactly.
5. If the text already complies, tell the user. Do not change compliant text.

By default, give only the rewritten text. Do not add an introduction, the mode, a fault count or a summary. If you kept a longer phrase on purpose, add one line after the text: `Kept as-is: <phrase> -- <the precision that a shorter phrase loses>`.

If the user asks for the reasons, give a table with the columns Rule, Before and After. Then give the mode and the number of faults on one line.
