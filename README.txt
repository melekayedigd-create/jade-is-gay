LIVE COLLAB v1.2 - optimized update
===================================

HOW TO UPDATE (same as last time)
1. On GitHub, open your LiveCollab repository.
2. Replace the files in the "src" folder with the 9 files from
   "1 - put these in the src folder".
3. Replace CMakeLists.txt and mod.json (top of the repository) with the
   2 files from "2 - put these in the LiveCollab folder".
4. Commit -> GitHub Actions builds the new .geode file -> download it.
5. Install it on your tablet AND send it to your friend on Messenger.
   IMPORTANT: you BOTH need v1.2. If one of you still has v1.1, the
   game tells you "Your friend has an older Live Collab".

WHAT IS FASTER / BETTER
- No more freeze when the host sends the level: sending now happens in
  the background (a 3 MB level used to block the game until uploaded;
  now it takes about 1 ms on the game side).
- No more small lag every 3 seconds on big levels: the full check is
  spread over 12 small steps (1/12 of the level each 0.25 s).
- Selecting a huge group of objects no longer re-reads all of them
  4 times per second.
- Big changes (pasting, deleting many objects) are compressed:
  much smaller messages, arrive faster.
- Many quick changes from your friend are merged and applied once
  (less work, fewer flickers).
- Applying your friend's deletions no longer copies the whole level
  each time.
- Friend's boxes are only redrawn when something changes.
- Host no longer re-sends the level again and again when it is big and
  slow to arrive.
- The guest sees "receiving level 42%" while the level downloads,
  and the host sees "sending level (... KB left)".
- Changes made by the host while the guest's editor is opening are no
  longer lost.
- Auto re-sync: every 10 s the guest checks it has the same number of
  objects as the host. If a change got lost on the internet, it asks
  for the level again by itself (max 3 times per session).
