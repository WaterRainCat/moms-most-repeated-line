# Idea: mom counted the chicken before dinner

The brief is one sentence (1–200 characters): the sentence the
entrant's mom has repeated ten thousand times, word for word the way
she says it, specific enough that the whole family hears her voice.
The judge compares lines two at a time and weighs, in order: (1) it
is the sentence mom repeats most often; (2) authenticity — it sounds
like a real mom said it ten thousand times, in her own words and
rhythm; (3) specificity — tied to an exact recurring moment (meals,
phone calls, leaving the house, money, studying); (4) a line only
this mom could say beats a line any mom could say, and one exact
detail always beats a generic line about moms being caring; (5)
humour that comes from the truth of growing up hearing it.

## Candidates

1. **(96 chars, chosen)** "Who ate the last piece of chicken, and
   don't look at your brother, I counted them before dinner."
2. **(103 chars)** "Did you eat yet, and don't lie to me, I can hear
   in your voice that you only had instant noodles again."
3. **(115 chars)** "Clean your room, I can't even see the floor, and
   if I find one more sock under your bed I'm donating the whole lot."
4. **(101 chars)** "Put on a jacket, it's freezing out there, and
   don't argue with me, I can see you shivering from here."

## Why the first one won

- **(1) On subject, one sentence:** it is the sentence itself, in
  mom's voice, exactly as she says it at the table — an accusation,
  a warning to the sibling, and the evidence, all in one breath.
  Nothing in it needs a second sentence to land.
- **(2) Authenticity:** this is how a real mom talks when dinner is
  served and something is missing — the question first, the
  pre-emptive "don't look at your brother" because she already knows
  the blame is about to fly, then the reveal. The rhythm is a mom
  who has run this interrogation a hundred times.
- **(3) Specificity:** the recurring moment is the dinner table, and
  the exact detail is "I counted them before dinner" — a checkable,
  slightly absurd piece of evidence only a mom who counts chicken
  pieces would have. It is not a line about moms in general; it is
  about this table, this chicken, this brother.
- **(4) Only this mom:** "Because I said so", "eat your vegetables",
  "money doesn't grow on trees" could come from any mom in any
  house. Nobody else's mom counted the chicken pieces before dinner
  and opens with it. The detail is the whole point of the brief.
- **(5) Humour from truth:** the joke is that she is right — she
  did count, and everyone at the table knows she did. The sibling
  blame-shifting ("don't look at your brother") is the part every
  family recognises instantly.

## Why the others lost

- Candidate 2 is warm and specific (the phone-call opener, instant
  noodles as the tell), and it was the closest runner-up. But it
  leans on mom's worry rather than mom's voice: "did you eat yet" is
  something nearly every mom says, and the line spends its detail on
  the child's diet instead of on something only this mom does.
  Weaker on 4.
- Candidate 3 has a good exact detail (one more sock under the bed)
  and a funny threat, but "clean your room" is one of the most
  generic mom openings there is, and the donation threat is a gag
  rather than a line she has actually said ten thousand times.
  Weaker on 2 and 4.
- Candidate 4 is instantly recognisable, but "put on a jacket, it's
  freezing" is the single most clichéd mom line in existence — the
  brief explicitly warns that a generic line loses to a line only
  your mom could say. It has no exact detail at all. Weakest on 3
  and 4.

## Implementation

`main.py` (Python 3.13 standard library only, no network) writes the
chosen line plus a trailing newline to `$MAKEFUN_OUTPUT_DIR/entry.txt`,
defaulting to `/output` and creating the directory if needed. It
validates the line before writing — non-blank, no leading/trailing
whitespace, no double spaces, single line, at most 200 characters
(the gate), exactly one sentence (one terminal period, no ". " inside,
no ! or ?), and carrying the exact detail that makes it this mom's
line ("counted") — and exits non-zero if validation fails. The write
is atomic (temp file + rename) and the file is read back, re-checked
against the validated line, and re-checked against the 1–200
character gate.
