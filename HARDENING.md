<!-- markdownlint-disable -->

# Hardening Report: release-plz--action/v0.5.147

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **release-plz--action/v0.5.147** was hardened automatically. 31 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Install release-plz' step puts an expression straight into the run: script: `release-plz@${{ inputs.version }}\`. A crafted version value can inject shell commands. Fix: pass it through env (e.g. RELEASE_PLZ_VERSION: ${{ inputs.version }}) and write "release-plz@${RELEASE_PLZ_VERSION}" in the script.

Locations:

- `action.yml:87`

### script-injection (severity: high)

Rule (a): the 'Run release-plz' step puts many expressions straight into the run: script. They include `if [[ -n "${{ inputs.config }}" ]]`, `CONFIG_PATH=("--config" "${{ inputs.config }}")`, `TOKEN=("--token" "${{ inputs.token }}")`, `FORGE=("--forge" "${{ inputs.forge }}")`, `ALT_REGISTRY=("--registry" "${{ inputs.registry }}")`, `MANIFEST_PATH=("--manifest-path" "${{ inputs.manifest_path }}")`, `--project-manifest "${{ inputs.project_manifest }}"`, `inputs.backend`, `inputs.verbose`, `inputs.dry_run` and `[[ -z "${{ inputs.command }}" || ... ]]`. Any of these inputs can break out of the quoting and run arbitrary commands. Fix: map each input to an env var and reference it double-quoted, e.g. "$INPUT_CONFIG".

Locations:

- `action.yml:98`

### github-env-injection (severity: high)

The 'Run release-plz' step writes command output to $GITHUB_OUTPUT without the printf '%s' ... | tr -d '\n\r' step: `echo "prs=$prs" >> "$GITHUB_OUTPUT"`, `echo "pr=$first_pr" >> "$GITHUB_OUTPUT"` and `echo "releases=$releases" >> "$GITHUB_OUTPUT"`. These values come from the JSON that release-plz prints, and that run is shaped by workflow inputs (config, manifest_path, registry). `jq -c` produces compact single-line JSON, which reduces the risk. Still, the check requires the newline strip, or random heredoc delimiters, before these writes.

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
index 100de99..b41f057 100644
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
+        INPUT_CONFIG: ${{ inputs.config }}
+        INPUT_VERBOSE: ${{ inputs.verbose }}
+        INPUT_DRY_RUN: ${{ inputs.dry_run }}
+        INPUT_TOKEN: ${{ inputs.token }}
+        INPUT_FORGE: ${{ inputs.forge }}
+        INPUT_BACKEND: ${{ inputs.backend }}
+        INPUT_REGISTRY: ${{ inputs.registry }}
+        INPUT_MANIFEST_PATH: ${{ inputs.manifest_path }}
+        INPUT_PROJECT_MANIFEST: ${{ inputs.project_manifest }}
+        INPUT_COMMAND: ${{ inputs.command }}
       run: |
-        if [[ -n "${{ inputs.config }}" ]]
+        if [[ -n "$INPUT_CONFIG" ]]
         then
-            echo "using config from '${{ inputs.config }}'"
+            echo "using config from '$INPUT_CONFIG'"
             # Use arrays so that inputs can contain spaces
-            CONFIG_PATH=("--config" "${{ inputs.config }}")
+            CONFIG_PATH=("--config" "$INPUT_CONFIG")
         else
             CONFIG_PATH=()
         fi
 
-        if [[ -n "${{ inputs.verbose }}" ]]
+        if [[ -n "$INPUT_VERBOSE" ]]
         then
             VERBOSE=("-v")
         else
             VERBOSE=()
         fi
 
-        if [[ -n "${{ inputs.dry_run }}" ]]
+        if [[ -n "$INPUT_DRY_RUN" ]]
         then
             DRY_RUN=("--dry-run")
         else
             DRY_RUN=()
         fi
 
-        if [[ -n "${{ inputs.token }}" ]]
+        if [[ -n "$INPUT_TOKEN" ]]
         then
             echo "using custom registry token'"
-            TOKEN=("--token" "${{ inputs.token }}")
+            TOKEN=("--token" "$INPUT_TOKEN")
         else
             TOKEN=()
         fi
 
-        if [[ -n "${{ inputs.forge }}" ]]
+        if [[ -n "$INPUT_FORGE" ]]
         then
-          echo "Using forge '${{ inputs.forge }}'"
-          FORGE=("--forge" "${{ inputs.forge }}")
-        elif [[ -n "${{ inputs.backend }}" ]]
+          echo "Using forge '$INPUT_FORGE'"
+          FORGE=("--forge" "$INPUT_FORGE")
+        elif [[ -n "$INPUT_BACKEND" ]]
         then
           echo "'backend' input is supported for backward compatibility. Use 'forge' instead."
-          echo "Using forge '${{ inputs.backend }}'"
-          FORGE=("--forge" "${{ inputs.backend }}")
+          echo "Using forge '$INPUT_BACKEND'"
+          FORGE=("--forge" "$INPUT_BACKEND")
         else
           echo "Using forge 'github'"
           FORGE=("--forge" "github")
         fi
 
-        if [[ -n "${{ inputs.registry }}" ]]
+        if [[ -n "$INPUT_REGISTRY" ]]
         then
-            echo "using registry '${{ inputs.registry }}'"
-            ALT_REGISTRY=("--registry" "${{ inputs.registry }}")
+            echo "using registry '$INPUT_REGISTRY'"
+            ALT_REGISTRY=("--registry" "$INPUT_REGISTRY")
         else
             ALT_REGISTRY=()
         fi
 
-        if [[ -n "${{ inputs.manifest_path }}" ]]
+        if [[ -n "$INPUT_MANIFEST_PATH" ]]
         then
-            echo "using manifest path '${{ inputs.manifest_path }}'"
-            MANIFEST_PATH=("--manifest-path" "${{ inputs.manifest_path }}")
-        elif [[ -n "${{ inputs.project_manifest }}" ]]
+            echo "using manifest path '$INPUT_MANIFEST_PATH'"
+            MANIFEST_PATH=("--manifest-path" "$INPUT_MANIFEST_PATH")
+        elif [[ -n "$INPUT_PROJECT_MANIFEST" ]]
         then
-            echo "us
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection, prior-fix

**Notes:**

action.yml: moved inputs.version into RELEASE_PLZ_VERSION env and quoted it in the Install step; moved all inputs (config, verbose, dry_run, token, forge, backend, registry, manifest_path, project_manifest, command) of the Run step into INPUT_* env vars referenced double-quoted, keeping upstream's arrays; prs/pr/releases are sanitized with printf '%s' | tr -d '\n\r' before writing to GITHUB_OUTPUT. No ${{ }} remains in run: scripts. Not run or tested.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

I quoted $release_output in the 'Run release-plz' step of action.yml: `echo "$release_output" | jq -c .releases`. The shell no longer splits the value on whitespace or expands glob characters in it before jq reads it. The release-pr branch of the same step already quoted its matching line (`echo "$release_pr_output"`), so this was the only spot left. Nothing was run to test the change.

