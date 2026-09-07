# Maintenance and session handoff

## Verified state — 2026-09-07

Key Lights **1.4.4** is published and available in the central Omarchy Plugin
Marketplace. Publication is complete; the next session can start with a new
feature or bug report.

- [Plugin page](https://omarchyplugins.com/plugin.html?id=io.github.milofax.keylights)
- [Release v1.4.4](https://github.com/Milofax/omarchy-keylights/releases/tag/v1.4.4)
- [Marketplace submission #3632](https://github.com/omacom/omarchy-plugin-marketplace/issues/3632)
- [Public catalog](https://omarchyplugins.com/catalog.json)

The release and verified Marketplace snapshot resolve to
`f0f4a314396ab4bcfdb588809a8964129c31290b` on `plugin`. The corresponding runtime
and user documentation on development `main` at
`d480b8fd210fef24bb2d22125ee7616bbb0c2630` are identical. Later handoff-only
commits on `main` do not require a plugin release.

Submission #3632 is closed with `listed` and `approved-and-verified` labels.
Its latest publication comment is from September 2. The live catalog's
September 7 compatibility check passed and observed the same upstream commit.
The project had no open GitHub issues or pull requests at this handoff.
These are dated observations; recheck online when asked for current status.

The public listing includes the description, installation command, release,
and a 900×650 desktop screenshot with both light controls on an empty workspace.
The actual published WebP was downloaded and visually inspected. The user
accepted the presentation. A tighter crop was mentioned as an optional polish,
not an outstanding task. Full browser rendering could not be checked because
no browser was connected in that session.

## Behavior to preserve

- Each light can be renamed inline and its complete row dragged up or down.
  Aliases and order persist across restarts and updates. Renaming is local to
  the plugin, not a change to the lamp's firmware name.
- Configured lights stay in the inventory when discovery temporarily misses
  them; the panel shows them as unreachable.
- Active switches have green tracks. Real lights should remain off except for
  brief, low-brightness hardware tests: the user finds them dazzling.
- A reachable, active light keeps the standalone bar icon visible. When every
  discovered light is reachable and off, the standalone slot collapses and a
  white outline icon remains in the system-tray drawer. This behavior was
  accepted after discussion; the earlier request for an always-visible slot
  is not an outstanding change. The tray widget must be present.
- Discovery errors and unreachable lights keep a standalone icon with a full
  cross. Names, ordering, error state, and tray behavior are documented in
  the README.
- Release 1.4.4 resolved the Marketplace review's remaining blocker by bounding
  every discovery/state/control HTTP response to 65,536 bytes. Preserve that
  shared boundary together with endpoint validation, bounded retries, private
  atomic preferences, plain-text labels, and tray lifecycle handling.

## Start a new task

1. Check `git status --short` and `git branch -vv`. Use `main` or a feature
   branch based on it for development; preserve unrelated local changes.
2. Read the README and the relevant implementation. `Panel.qml` coordinates
   panel state and processes; `LightControlRow.qml` owns row interactions;
   `KeyLightsLogic.js` contains state logic; `bin/keylights` handles discovery,
   control, setup, and preferences; `bin/keylights-tray` provides the tray item.
3. For a bug, establish the failing behavior with fixtures or an appropriate
   UI test before changing it. Use the repository's TDD and diagnosis skills
   when applicable. `tests/qml/tst_light_control_row.qml` exercises real mouse
   interactions for dragging and renaming.
4. Run `./tests/run` for runtime changes. Requirements are listed under
   Development in the README. The suite uses temporary fixtures and does not
   contact real lamps or change the host network. Use
   `KEYLIGHTS_TEST_REQUIRE_DBUS=1 ./tests/run` when validating tray lifecycle
   so an unavailable isolated session bus becomes a failure rather than a skip.
5. For visible UI changes, check the installed version and actual interaction
   as well as the tests. Use the Omarchy skills for local desktop customization.
   Record anything not verified, including unavailable hardware or desktop UI.

Preferences live at `~/.config/omarchy/keylights/preferences.json`; retain that
file during development. See the README for its format and supported commands.
Use `KEYLIGHTS_PREFERENCES_FILE` with a temporary path in tests.

Historical network diagnosis identified possible stale discovery and
cross-subnet connectivity issues. This handoff did not re-test current lamp
reachability or router configuration. For a new connectivity failure, gather
fresh discovery and TCP 9123 evidence; reflected mDNS alone does not establish
control connectivity. Keep credentials in the authorized secret manager and
resolve its authorized vault when needed; never copy secrets into source,
handoffs, screenshots, or command output.

## Release and Marketplace workflow

`main` includes development skills and Claude skill symlinks. `plugin` is the
GitHub default branch and the branch cloned by `omarchy plugin add`. Omarchy
rejects symlinks in plugins, so merging the whole development tree into
`plugin` would break installation. Use an isolated release worktree based on
`origin/plugin` and transfer only the intended plugin payload, documentation,
and tests, reviewing the resulting diff. Keep `.agents/`, `.claude/`,
`skills-lock.json`, `bin/update-skills`, and the development handoff out of that
release tree. Inspect the current release tree when selecting files rather
than assuming new runtime files are already covered by an old list.

For an intentional new release:

1. Finish and test the feature or fix on the development branch. Update the
   manifest version, user documentation, and preview if behavior or appearance
   changed. Keep the screenshot free of unrelated windows and private data.
2. Prepare the release tree on `plugin`, inspect for unintended files and
   symlinks, and run the appropriate tests there. Run
   `omarchy plugin validate /absolute/path/to/release-worktree` on the complete
   installable tree as well as the suite's staged-payload validation.
3. Commit and push the release branch and create an annotated version tag from
   that exact release commit. Publish a GitHub release with behavior changes,
   validation evidence, and update instructions. Tags are cut from `plugin`,
   not `main`.
4. Consult the Marketplace's current publishing and verification instructions
   before submitting an update. Verification covers an exact commit, not all
   later versions. Supply the release commit and targeted evidence; address
   feedback and resubmit when necessary.
5. Verify the actual public `catalog.json` entry for
   `io.github.milofax.keylights`: version, install availability, verification
   commit/coverage, compatibility status, description, and preview URLs.
   Check the public preview and page; a closed submission alone is insufficient
   evidence of a complete public listing.
6. Update this handoff with the release, links, verification state, and any
   remaining work. Distinguish published, submitted, and awaiting verification.

For review with Claude through Herdr, use the available `herdr-fleet` skill
before agent/tab operations. Reviews should reference an exact commit or diff
and avoid issuing real lamp control commands.

For documentation-only maintenance on `main`, check the diff and referenced
paths, commit, and push `main`. Leave the released version and verified plugin
snapshot unchanged unless the task actually calls for a new release.
