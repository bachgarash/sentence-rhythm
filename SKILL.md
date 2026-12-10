---
name: sentence-rhythm
description: Vary sentence length so prose reads with rhythm instead of droning (Gary Provost's "write music" rule). Use whenever writing or editing any prose of more than three sentences, including explanations, docs, READMEs, PR descriptions, commit bodies, emails, Slack messages, and summaries. Also use when someone asks to make writing less monotonous, more readable, or better paced.
---

# Sentence Rhythm

Writing that uses the same sentence length over and over gets dull. Readers hear prose even when they read it silently, and a run of same-sized sentences sounds like a stuck record. Mix short, medium, and long sentences so the text has a rhythm.

## The source

From Gary Provost, *100 Ways to Improve Your Writing*:

> This sentence has five words. Here are five more words. Five-word sentences are fine. But several together become monotonous. Listen to what is happening. The writing is getting boring. The sound of it drones. It's like a stuck record. The ear demands some variety.
>
> Now listen. I vary the sentence length, and I create music. Music. The writing sings. It has a pleasant rhythm, a lilt, a harmony. I use short sentences. And I use sentences of medium length. And sometimes, when I am certain the reader is rested, I will engage him with a sentence of considerable length, a sentence that burns with energy and builds with all the impetus of a crescendo, the roll of the drums, the crash of the cymbals–sounds that say listen to this, it is important.
>
> So write with a combination of short, medium, and long sentences. Create a sound that pleases the reader's ear. Don't just write words. Write music.

## When it applies

Apply it to any prose block longer than three sentences. Code, commands, tables, and terse bullet lists are exempt. Bullets that run to several sentences each are not.

## How to write

1. **Three lengths.** Short is 1–7 words, medium is 8–20, and long is 21 or more.
2. **Never three in a row.** Don't let three consecutive sentences sit in the same length band, and don't let three of them open the same way (subject-verb, "This...", "The...").
3. **Short sentences hit hardest.** Put one right after a long sentence, or use it to land a key point, a warning, or a verdict. Fragments are fine when they're deliberate.
4. **Save long sentences for build-up.** Use one when the reader has context and the idea gains from momentum: a chain of causes, a list that builds, a conclusion that pulls threads together. Use one or two per paragraph, not more.
5. **Medium sentences carry the load.** Most explanation lives here. Rhythm comes from breaking them up, not from getting rid of them.
6. **Clarity wins.** Never pad a sentence to make it long or cut a needed clause to make it short. If rhythm and precision conflict, keep the precision and fix the rhythm in the sentences around it.
7. **Don't fall into a new pattern.** Short-long-short-long repeated mechanically is as monotonous as all-medium. Vary the variation.

## Self-check before sending

Before sending prose over three sentences, do a quick pass:

- Count words per sentence for each paragraph. Does any run of three land in one band? If so, merge two of them or split one.
- Is there at least one short sentence and, in longer pieces, at least one long one?
- Does the most important point get a short sentence or the climax of a long one?
- Read it in your head. If it drones, rework it.

## Example

**Monotonous (all medium, same structure):**
> The service retries failed requests three times. The retry uses exponential backoff with jitter. The timeout for each attempt is two seconds. The circuit breaker opens after ten failures. The breaker resets after thirty seconds.

**With rhythm:**
> The service retries failed requests up to three times. Each attempt gets two seconds, with exponential backoff and jitter between tries so clients don't hammer a struggling dependency all at once. Ten failures in a row and the circuit breaker opens. Thirty seconds later, it resets.

Same facts, and the second version reads more easily.
