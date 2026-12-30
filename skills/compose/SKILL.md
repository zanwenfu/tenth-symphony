---
description: Compose an original piece for orchestra and have it recorded, with a link to hear it in a concert hall. Use when the user asks for orchestral music, a symphony, or a piece written about a place, a feeling, a story or a picture, or asks to change a piece made with Tenth Symphony.
argument-hint: what the piece is about
---

Compose a piece for orchestra with the tenth-symphony tools. What it is about: $ARGUMENTS

1. Call `read_guide` if you have not read it in this conversation. It has the score format, the instruments and the craft.
2. If the user has said little, choose the idea yourself and say it in a sentence. Ask only if you cannot begin.
3. Send the whole score with `write_score`. Fix what the check finds with `edit_score`, not by sending the score again.
4. When there are no errors, review the score against the guide's checklist and improve its two plainest passages.
5. Send it with `record_score` and give the user the link right away. Then call `recording_status` until it is ready.
6. Describe the piece in a few short lines for someone who may not read music. Show the score's text only if asked.

To change a piece, call `read_score` with the id at the end of its link, then `edit_score` and `record_score`. The new version has its own link.
