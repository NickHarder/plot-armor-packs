# Contributing a pack

1. Fork this repository and add `packs/<id>.json` (see the README for the shape). An `id` is
   lowercase words joined by hyphens, usually the title's.
2. Put full names in `strong` (they blur alone) and bare first names or surnames in `weak` (they
   blur only beside the title or a strong term). Never a plot event as a sentence: the linter
   refuses "X dies", and so would a reader.
3. Add `first_appearance` for any term whose first episode you know, as `S2E5`. A wrong, too-early
   episode would show a name to someone who has not met it yet; leave a term out when unsure.
4. Name yourself, and anyone who helped, in `credit`.
5. Open a pull request. The check runs on it; fix what it reports. A maintainer reviews the terms
   and merges, and the next weekly build publishes the pack.

By contributing you agree that your pack is published under CC BY-SA 4.0.

# Listing a known spoiler picture

1. Make the picture's fingerprint with the add-on's own code: in Plot Armor's repository, run
   `node scripts/build_addon.ts`, then `node scripts/fingerprint_picture.ts the-picture.jpg`. The
   picture stays on your computer; only the 16-character fingerprint is printed.
2. Add it to `fingerprints/<pack-id>.json` (see the README for the shape), with a short
   description of what the picture shows, so a reviewer can tell it spoils.
3. List only pictures that spoil: a death, a reveal, an ending. Posters, cast photos and ordinary
   stills are for the picture match, not this list.
4. Open a pull request. The check runs on it; a maintainer reviews and merges, and the next weekly
   build publishes the list, fingerprints only.

