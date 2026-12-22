# Plot Armor community packs

Spoiler packs written by people who know a show, for
[Plot Armor](https://chromewebstore.google.com/detail/plot-armor/lgadnhmifdlafjompobnbaoogfjcjnej),
a Chrome extension. A pack lists the names and words that spoil a title; the extension blurs
them on the pages a person reads. Packs here are reviewed by pull request, checked automatically,
and, once merged, carried in the extension's signed daily file with a **Community** badge.

## What a pack looks like

One JSON file per title in `packs/`, named after the pack's `id`, in the
pack schema (below, and in `schema.json` here):

```json
{
  "schema_version": 1,
  "id": "harbor-lights",
  "title": "Harbor Lights",
  "quality": "community",
  "aliases": ["Harbor Lights"],
  "triggers": ["Harbor Lights", "#HarborLights"],
  "strong": ["Ottoline Varga", "Brannock Hale"],
  "weak": ["Varga"],
  "require_context_for": [],
  "exclude_phrases": [],
  "first_appearance": { "Ottoline Varga": "S1E1" },
  "credit": "Your name or handle, and anyone who helped"
}
```

Plot Armor can write one for you: on its settings page, add your own words, then choose "Export your
own words as a pack".

## The rules a pack must pass

Every pull request runs the same check the weekly build runs before signing:

- the file is named after its `id`, its `quality` is `community`, and `credit` names its authors;
- its `id` is not one of the extension's curated packs;
- it passes the schema, and the linters: no common English word as a strong term, no term that
  reads as a spoiler sentence, no slur, no link or markup;
- its terms blur at most 1% of a corpus of ordinary pages;
- a new version keeps at least four fifths of the strong terms of the version already published.

A maintainer then reviews the terms and merges. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Known spoiler pictures

`fingerprints/` lists spoiler memes and stills that people have already flagged, for the
Plot Armor Images add-on. A picture is never stored here: only its fingerprint, 64 bits made from
the picture shrunk to 9 by 8 grey dots, which cannot be turned back into the picture. The add-on
makes the same fingerprint of a picture on a page and blurs it when it is close to a listed one for
a title the person blocks, even when it was resized or re-saved.

One file per pack, named after the pack's id, for a pack the extension carries (curated, community
or generated):

```json
{
  "pack_id": "harbor-lights",
  "credit": "Your name or handle",
  "pictures": [
    { "fingerprint": "a5c3e19b0f72d846", "description": "Lighthouse meme with the season 2 twist" }
  ]
}
```

The description is for the reviewer only and is never published; keep it short, with no link.
A fingerprint that is too plain (a nearly blank picture) is refused, as it would match many
unrelated pictures. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to make one.

## Licence

Everything here is under [CC BY-SA 4.0](LICENSE): anyone may use and adapt the packs, crediting
their authors (the `credit` field) and sharing adaptations under the same licence.
