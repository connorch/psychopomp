# Motion explainer on Fleetfizz

Use the [Psychopomp playbook](SKILL.md) and its linked guides for the film,
including style, timing, review, and engine extensions. These instructions cover
the local installation, voice selection, and delivery.

## Workspace

Fleetfizz links `~/.local/share/psychopomp` to the deployed revision. A Ship
resets and cleans that clone. Author scenes and engine changes in a separate
writable checkout of `connorch/psychopomp` at that revision. Run the playbook's
commands from that workspace so changes to the engine appear in the film.
Keep scene source and media local. The fork is public.

## Narration

Silent films need no credentials. For narrated films, use ElevenLabs v4 with
the playbook's Rust workflow. Add `.format("mp3_44100_128")` to the voice
because the account does not support the 192 kbps default. Preview cost first.
For synthesis, read the key from the macOS login keychain in a subshell.

```sh
(
  ELEVENLABS_API_KEY="$(security find-generic-password -s elevenlabs -a api-key -w)" || exit 1
  export ELEVENLABS_API_KEY
  cargo run -p "psychopomp-$slug"
)
```

Honor a requested voice. Otherwise pick a voice that fits the subject.

| Voice | ElevenLabs ID | Character |
| --- | --- | --- |
| Damian | `Vep3bcB7LhKa3wfjMiI6` | Deep, intimate, dark |
| George | `JBFqnCBsd6RMkjVDRZzb` | Warm British storyteller |
| Brian | `nPczCjzI2devNBz1zQrb` | Deep, resonant narrator |
| Tarquin | `7cOBG34AiHrAzs842Rdi` | British, Received Pronunciation |
| Clyde | `QMJTqaMXmGnG8TCm8WQG` | Vintage radio announcer |

For a request outside the roster, search the ElevenLabs Voice Library. Adapt
the filters to the brief. Use `search` only for qualities the filters miss.
Choose by description before synthesizing. First use adds a voice to the account.

```sh
curl -fsS -H "xi-api-key: $(security find-generic-password -s elevenlabs -a api-key -w)" \
  'https://api.elevenlabs.io/v1/shared-voices?gender=female&age=old&language=en&sort=usage_character_count_1y&page_size=10' |
  jq -r '.voices[] | select(.free_users_allowed) | [.voice_id, .name, .accent, .description] | @tsv'
```

## Delivery

After verification, choose a legible poster frame from the finished film.
Use the render's theme and set `slug`, `reel`, and `time` to the film's slug,
plan path, and poster timestamp.

```sh
cargo run --release -- plan frame "$reel" "$time" "output/$slug-poster.png" --shutter --theme neutral
vaut put --private --at "videos/$slug.mp4" "output/$slug.mp4"
vaut put --private --at "videos/$slug-poster.png" "output/$slug-poster.png"
```

Use `--force` only to replace the same film. Use `--public` in place of
`--private` only on explicit request. Return both URLs, the local MP4 path,
duration, and voice if narrated.
