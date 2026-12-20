# Motion explainer on Fleetfizz

Use the [Psychopomp playbook](SKILL.md) and its linked guides for the film,
including style, timing, review, and engine extensions. These instructions cover
the local installation, voice selection, and delivery.

## Workspace

Stop on any command failure and preserve the worktree. Use a unique kebab-case `slug` per film. Keep private projects on this Mac.
Fleetfizz resets its managed clone, so use it only to read the deployed pin.
Use the development clone for temporary worktrees. If missing, clone
`https://github.com/connorch/psychopomp.git` into `~/Projects/psychopomp`.
Verify that origin is the fork before pushing. Never push or open PRs upstream.

```sh
repo="$HOME/Projects/psychopomp"
project="$HOME/.local/share/psychopomp-scenes/$slug"
pin=$(git -C "$HOME/.local/share/psychopomp" rev-parse HEAD)
if test -f "$project/engine.sha"; then pin=$(cat "$project/engine.sha"); fi
git -C "$repo" fetch origin main
git -C "$repo" cat-file -e "$pin^{commit}" || git -C "$repo" fetch origin "$pin"
mkdir -p "$project"
work="$project/work"
git -C "$repo" worktree add --detach "$work" "$pin"
cd "$work"
scene="$work/scenes/$slug"
```

Never overwrite a bundled scene or an active edit. For a
revision copy `$project/scene` to `$scene` before editing. Older standalone
projects without that layout need an explicit port, never overwrite them.
For a new film create the Scene Program in `$scene`. Keep its inputs, plans,
narration and media lock there. Run the playbook from `$work`. Keep engine
edits separate from private scene files and scene registrations.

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
mkdir -p "$project/output"
cp "output/$slug.mp4" "output/$slug-poster.png" "$project/output/"
vaut put --private --at "videos/$slug.mp4" "output/$slug.mp4"
vaut put --private --at "videos/$slug-poster.png" "output/$slug-poster.png"
```

Use `--force` only to replace the same film. Use `--public` in place of
`--private` only on explicit request. Return both URLs, the permanent MP4 path under `$project/output`,
duration, and voice if narrated.

## Finish the project

1. If the engine changed, commit only reusable engine files and focused tests
   on a new branch. Inspect the staged diff and the entire branch against
   `origin/main` for private material. Keep scene-specific lockfile and
   `verify.json` changes local. Record the exact engine revision used to render
   before any rebase. Keep a local ref at that SHA across rebases and squash merges.
2. Save the scene before cleanup. If a previous save was interrupted, recover
   it from `$project/previous` before continuing.

   ```sh
   (
     set -eu
     test ! -e "$project/previous"
     if test -d "$project/scene"; then
       mkdir "$project/previous"
       mv "$project/scene" "$project/engine.sha" "$project/previous/"
     fi
     mv "$scene" "$project/scene"
     git rev-parse HEAD > "$project/engine.sha"
     test -f "$project/scene/Cargo.toml"
     test "$(cat "$project/engine.sha")" = "$(git rev-parse HEAD)"
   )
   ```

   Only after success, remove the backup created by this save.
   Inspect `git status` and restore only disposable workspace edits made for
   this private scene before switching branches.

3. For engine changes only, rebase the engine branch onto current fork main.
   When revising an old film, cherry-pick just the new engine commits onto
   current main instead. Verify the changes per the playbook. Automatically
   open a real engine-only PR against **connorch/psychopomp**, resolve review
   findings, wait for passing checks and merge normally. Never publish scene
   material, including examples, narration or generated files, to the public fork.
4. After each engine merge, fetch fork main and verify it contains the merge.
   Set only `repos.items.connorch-psychopomp.ref` in
   `~/.config/fleetfizz/config.jsonc` to the full current fork main SHA,
   then run `fizz ship` automatically. Report any failed or offline machines.
   Leave the pin alone for scene-only work. Sync Kit's upstream only on request.
5. After success, run `cd "$repo" && git worktree remove "$work"` without
   force. On failure or interruption preserve the
   worktree and any unfinished changes. Report the recovery paths and resume
   there on retry (`git worktree list`).
