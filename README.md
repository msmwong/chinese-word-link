# Chinese Word Link · 詞語連線

A tablet-friendly Chinese vocabulary game: five shuffled traditional Chinese words on top, five corresponding pictures below. Tap a word to hear it read aloud in Hong Kong Cantonese, then tap or drag to connect it to the picture. Correct links stay visible; errors allow a retry. No timer, sign-in, server, or tracking.

## Play

Serve `index.html` over HTTP or enable GitHub Pages for the `main` branch, root directory. The website uses the device's Cantonese speech synthesis, prioritizing the same female Hong Kong voice as Number Quest when available. If a suitable local voice is missing or fails to start, the game automatically plays bundled eSpeak NG Cantonese clips (voice-backup.js). The bundled voice is synthesized, not the iPad’s native female voice. Correct and incorrect matches play distinct cheerful and retry cues.

## Add more vocabulary

The self-contained `index.html` stores the deck as JSON in the `<script id="card-data" type="application/json">` element. Each entry contains a unique `id`, Traditional Chinese `word`, English accessibility `description`, and `picture` (a JPEG data URI). Append new unique entries and provide matching audio clips in voice-backup.js; the game automatically includes them in its five-card rotation. Keep the supplied-picture labels out of the visible image area where practical so the answer is not revealed. A full cycle includes all words; the final partial group is supplemented by review cards.

Initial deck: 16 vocabulary cards supplied by the owner; only the illustration portions are displayed. New pictures and words can be added without changing game logic.
