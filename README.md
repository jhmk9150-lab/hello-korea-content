# KoreHop · Korean learning content

KoreHop downloads signed learning materials. Progress and voice synthesis stay on the device.

## Lesson sequence

- `curriculum.json` starts with 14 consonants in three groups and 10 vowels in two groups. The remaining 11 lessons introduce syllable construction, words, double consonants, compound vowels, final consonants and linking.
- `goal_units.json` contains 24 objectives with five steps each. Each step has a model, guided practice and an independent check. The app schedules later recall and chooses a starting point using the placement test.
- `catalog.json` supplies diagnostic and practice questions. The `daily_*.json` banks supply supporting activities. Completing a lesson earns attendance once per day.
- `hangul.json` maps letters to stroke paths, word examples and illustrations. Its older practice groupings remain available for free practice.
- `speech.json` contains the Korean source text for on-device synthesis. `art.json` resolves illustration IDs.

## Publishing

Preserve stable IDs and increment the revision of changed catalog items. Publish only after the signature, references, options, illustrations and speech mappings pass checks. The reader 2 channel is `releases/download/learner-v2/latest.json`. It points to immutable content by sequence and SHA-256. Older clients continue to use the default release, content-3. Source commits alone do not update apps.