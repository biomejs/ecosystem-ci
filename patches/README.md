# Project patches

Patches are a last resort for fixing failures. When Biome fails to run on a project, investigate it as
a likely Biome bug first. Catching those bugs is the purpose of ecosystem CI;
patching the project to hide a Biome bug defeats that purpose.

Patches can also add minimal Biome configuration to projects that do not already
use Biome, so ecosystem CI can test them.

Store patches as `patches/<project-id>.patch` and set `patch` on the
project's matrix entry in `.github/workflows/ecosystem-ci.yml`:

```yaml
- id: cline
  repository: cline/cline
  ref: 48d63852745460ff0fa3dfcc0457bbe2493841de
  patch: patches/cline.patch
```

Create a patch against the project's pinned `ref`. From a clean checkout of that
project, make the compatibility edits, then run:

```sh
git add -- path/to/changed-file path/to/new-file
git diff --cached --binary > /path/to/ecosystem-ci/patches/<project-id>.patch
```

Patch paths must be relative to the target repository root, even when the matrix
sets `working-directory`. If the project uses a sparse checkout, the patched files
must be included in that checkout.

CI applies the patch with `git apply --index` before `biome migrate --write` and
all five check repetitions. Staging the patch keeps it out of the migration change
count. The recorded repository commit remains the upstream pinned commit.
Projects without a `patch` entry run as usual. A missing or conflicting patch
skips migration and checks for that project. CI writes an error report placeholder
and a failure outcome, and target metadata records an execution error. The job
continues so report uploads and Discord notifications still run.
The placeholder identifies `errorPhase: "patch"`, and the Discord result says
"Project patch failed; Biome was not run". The patch step's log contains Git's
error details.

For failures, only add a patch after confirming the cause is in the project itself and
cannot reasonably be resolved by fixing Biome or updating the pinned ref. Keep
the patch minimal and document why it is necessary here. Recheck patches when
updating pinned refs and remove them when upstream no longer needs the fix.

## Included patches

- `cline.patch`: sets `apps/vscode/biome.jsonc` to `root: false` so the root-level
  check can load it as a nested configuration.
- `ten-framework.patch`: corrects the doodler frontend's `extends` path to the
  repository's root `biome.json`.
- `liam.patch`: adds the required `level: "error"` to the docs application's
  `noRestrictedImports` rule, preserving its restricted import paths.

The following patches add a root Biome configuration to projects that do not use Biome.
The formatter is always enabled, even when a project uses a formatter Biome
cannot match, because the goal is to run Biome over as much real code as
possible. Formatter options follow the project's own style where it has one.
Each config mirrors the project's lint ignores and turns off recommended rules
that conflict with the project's conventions in bulk, so new diagnostics stand
out against the baseline. Vue projects enable full Vue support, template
formatting, and every rule in the `vue` domain.
Import sorting stays enabled to exercise more of Biome, except in Kibana.
Paths that the project's `.gitignore` already covers are not listed, because
`vcs.useIgnoreFile` handles them. Committed build output, test data, and fixture
workspaces are force-ignored with `!!` so the scanner never indexes them. Vendored
and generated sources that the project imports, along with type declarations, use
a regular `!` exclusion so they stay available to the scanner.

- `vscode.patch`: follows VS Code's `tsfmt` indentation and quote style. Enables
  parameter decorators and JSONC parsing.
- `vue.patch`: mirrors vuejs/core's Prettier options and parses the in-DOM
  template examples as Vue.
- `sentry.patch`: mirrors Sentry's `oxfmt` options and `oxlint` ignores.
- `kibana.patch`: mirrors Kibana's Prettier options and `.eslintignore`, and uses
  the classic JSX runtime. Import sorting is off because its ~67,000 diagnostics
  grow the JSON report from 7 MB to 28 MB, which risks exceeding the ingest
  Worker's 128 MB memory limit.
- `reka-ui.patch`: approximates reka-ui's ESLint Stylistic style and enables
  Tailwind directives.
- `it-tools.patch`: follows it-tools' `.prettierrc`.
- `ant-design-vue.patch`: mirrors ant-design-vue's Prettier options, Prettier
  ignores, and ESLint ignores.
- `gitlab.patch`: mirrors GitLab's Prettier options and ESLint ignores. It
  force-ignores the generated GraphQL API reference in `doc/` and `doc-locale/`
  because rendering format diffs for those files with the JSON reporter takes
  minutes.
- `primevue.patch`: mirrors PrimeVue's Prettier options and ignores, and enables
  Tailwind directives.
- `npmx.patch`: mirrors npmx's `oxfmt` options and enables Tailwind directives for
  its UnoCSS `@apply` usage. It force-ignores the recorded API responses in
  `test/fixtures`.
