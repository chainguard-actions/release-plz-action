<!-- markdownlint-disable -->

# Hardening Report: release-plz--action/v0.5.149

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **release-plz--action/v0.5.149** was hardened automatically. 31 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Install release-plz' step puts an expression straight into the run: script: `release-plz@${{ inputs.version }}\`. Whoever calls the action controls the version input, and that value becomes part of the shell script before bash runs it. Fix: move it into an env var (VERSION: ${{ inputs.version }}) and quote it: "release-plz@${VERSION}".

Locations:

- `action.yml:87`

### script-injection (severity: high)

Rule (a): the 'Run release-plz' step puts many expressions straight into the run: script, for example `if [[ -n "${{ inputs.config }}" ]]`, `CONFIG_PATH=("--config" "${{ inputs.config }}")`, `TOKEN=("--token" "${{ inputs.token }}")`, `FORGE=("--forge" "${{ inputs.forge }}")`, `ALT_REGISTRY=("--registry" "${{ inputs.registry }}")`, `MANIFEST_PATH=("--manifest-path" "${{ inputs.manifest_path }}")`, `echo "using manifest path '${{ inputs.project_manifest }}'"` and `if [[ -z "${{ inputs.command }}" || ...`. Inputs affected: config, verbose, dry_run, token, forge, backend, registry, manifest_path, project_manifest and command. A value containing a quote and shell metacharacters can run arbitrary commands. Fix: pass each input through env: and use quoted shell variables. Related: line 204 expands a variable unquoted, `releases=$(echo $release_output | jq -c .releases)`, and it should be "$release_output".

Locations:

- `action.yml:98`
- `action.yml:204`

### github-env-injection (severity: high)

The 'Run release-plz' step writes values to $GITHUB_OUTPUT without the `printf '%s' ... | tr -d '\n\r'` sanitization step. The values come from release-plz output, and release-plz runs with arguments taken from the inputs (config, manifest_path, registry, etc.) and with repository content. The writes are `echo "prs=$prs" >> "$GITHUB_OUTPUT"` (line 177), `echo "pr=$first_pr" >> "$GITHUB_OUTPUT"` (line 186) and `echo "releases=$releases" >> "$GITHUB_OUTPUT"` (line 205). Fix: strip newlines from each value before writing it, or write it between heredoc delimiters generated from a secure random source.

Locations:

- `action.yml:177`
- `action.yml:186`
- `action.yml:205`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step "Install release-plz"; move to env: map

Locations:

- `action.yml:87`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.config }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:98`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.config }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:100`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.config }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:102`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.verbose }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:107`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.dry_run }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:114`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.token }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:121`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.token }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:124`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.forge }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:129`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.forge }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:131`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.forge }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:132`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.backend }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:133`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.backend }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:136`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.backend }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:137`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.registry }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:143`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.registry }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:145`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.registry }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:146`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.manifest_path }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:151`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.manifest_path }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:153`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.manifest_path }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:154`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.project_manifest }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:155`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.project_manifest }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:157`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.project_manifest }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:158`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.command }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:163`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.command }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:163`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.command }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:190`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.command }}" appears directly in run: block of step "Run release-plz"; move to env: map

Locations:

- `action.yml:190`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index d66a4c0..f89b975 100644
--- a/action.yml
+++ b/action.yml
@@ -82,85 +82,98 @@ runs:
     # version of this action.
     - name: Install release-plz
       shell: bash
+      env:
+        RELEASE_PLZ_VERSION: ${{ inputs.version }}
       run: |
         cargo-binstall \
-            release-plz@${{ inputs.version }}\
+            "release-plz@${RELEASE_PLZ_VERSION}"\
             --force\
             --strategies=crate-meta-data,compile\
             --no-confirm
     - name: Configure git user from GitHub token
       if: ${{ (inputs.forge || inputs.backend || 'github') == 'github' }}
       uses: release-plz/git-config@59144859caf016f8b817a2ac9b051578729173c4
     - name: Run release-plz
       id: release-plz
       shell: bash
+      env:
+        RP_INPUT_CONFIG: ${{ inputs.config }}
+        RP_INPUT_VERBOSE: ${{ inputs.verbose }}
+        RP_INPUT_DRY_RUN: ${{ inputs.dry_run }}
+        RP_INPUT_TOKEN: ${{ inputs.token }}
+        RP_INPUT_FORGE: ${{ inputs.forge }}
+        RP_INPUT_BACKEND: ${{ inputs.backend }}
+        RP_INPUT_REGISTRY: ${{ inputs.registry }}
+        RP_INPUT_MANIFEST_PATH: ${{ inputs.manifest_path }}
+        RP_INPUT_PROJECT_MANIFEST: ${{ inputs.project_manifest }}
+        RP_INPUT_COMMAND: ${{ inputs.command }}
       run: |
-        if [[ -n "${{ inputs.config }}" ]]
+        if [[ -n "${RP_INPUT_CONFIG}" ]]
         then
-            echo "using config from '${{ inputs.config }}'"
+            echo "using config from '${RP_INPUT_CONFIG}'"
             # Use arrays so that inputs can contain spaces
-            CONFIG_PATH=("--config" "${{ inputs.config }}")
+            CONFIG_PATH=("--config" "${RP_INPUT_CONFIG}")
         else
             CONFIG_PATH=()
         fi
 
-        if [[ -n "${{ inputs.verbose }}" ]]
+        if [[ -n "${RP_INPUT_VERBOSE}" ]]
         then
             VERBOSE=("-v")
         else
             VERBOSE=()
         fi
 
-        if [[ -n "${{ inputs.dry_run }}" ]]
+        if [[ -n "${RP_INPUT_DRY_RUN}" ]]
         then
             DRY_RUN=("--dry-run")
         else
             DRY_RUN=()
         fi
 
-        if [[ -n "${{ inputs.token }}" ]]
+        if [[ -n "${RP_INPUT_TOKEN}" ]]
         then
             echo "using custom registry token'"
-            TOKEN=("--token" "${{ inputs.token }}")
+            TOKEN=("--token" "${RP_INPUT_TOKEN}")
         else
             TOKEN=()
         fi
 
-        if [[ -n "${{ inputs.forge }}" ]]
+        if [[ -n "${RP_INPUT_FORGE}" ]]
         then
-          echo "Using forge '${{ inputs.forge }}'"
-          FORGE=("--forge" "${{ inputs.forge }}")
-        elif [[ -n "${{ inputs.backend }}" ]]
+          echo "Using forge '${RP_INPUT_FORGE}'"
+          FORGE=("--forge" "${RP_INPUT_FORGE}")
+        elif [[ -n "${RP_INPUT_BACKEND}" ]]
         then
           echo "'backend' input is supported for backward compatibility. Use 'forge' instead."
-          echo "Using forge '${{ inputs.backend }}'"
-          FORGE=("--forge" "${{ inputs.backend }}")
+          echo "Using forge '${RP_INPUT_BACKEND}'"
+          FORGE=("--forge" "${RP_INPUT_BACKEND}")
         else
           echo "Using forge 'github'"
           FORGE=("--forge" "github")
         fi
 
-        if [[ -n "${{ inputs.registry }}" ]]
+        if [[ -n "${RP_INPUT_REGISTRY}" ]]
         then
-            echo "using registry '${{ inputs.registry }}'"
-            ALT_REGISTRY=("--registry" "${{ inputs.registry }}")
+            echo "using registry '${RP_INPUT_REGISTRY}'"
+            ALT_REGISTRY=("--registry" "${RP_INPUT_REGISTRY}")
         else
             ALT_REGISTRY=()
         fi
 
-        if [[ -n "${{ inputs.manifest_path }}" ]]
+        if [[ -n "${RP_INPUT_MANIFEST_PATH}" ]]
         then
-            echo "using manifest path '${{ inputs.manifest_path }}'"
-            MANIFEST_PATH=("--manifest-path" "${{ inputs.manifest_path }}")
-        elif [[ -n "${{ inputs.project_manifest }}" ]]
+            echo "using manifest path '${RP_INPUT_MANIFEST_PATH}'"
+            MANIFEST_PATH=("--man
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection, prior-fix

**Notes:**

Moved inputs.version into env RELEASE_PLZ_VERSION (quoted use) in Install step. Moved all inputs (config, verbose, dry_run, token, forge, backend, registry, manifest_path, project_manifest, command) in Run release-plz step into RP_INPUT_* env vars and referenced them as quoted shell variables; arrays preserved. Quoted $release_output in jq pipe. Sanitized prs, pr, releases with printf '%s' | tr -d '\n\r' before writing to GITHUB_OUTPUT (values are single-line jq -c JSON, so behaviour unchanged). Matches previous harden patch.

