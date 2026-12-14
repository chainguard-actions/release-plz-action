<!-- markdownlint-disable -->

# Hardening Report: release-plz--action/v0.5.148

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **release-plz--action/v0.5.148** was hardened automatically. 30 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Install release-plz' step puts an expression straight into the run script: `release-plz@${{ inputs.version }}\`. A crafted version input can inject shell commands. Fix: pass it through env (VERSION: ${{ inputs.version }}) and use "release-plz@${VERSION}".

Locations:

- `action.yml:87`

### script-injection (severity: high)

Rule (a): the 'Run release-plz' step puts many expressions straight into the run script, for example `if [[ -n "${{ inputs.config }}" ]]`, `CONFIG_PATH=("--config" "${{ inputs.config }}")` and `TOKEN=("--token" "${{ inputs.token }}")`. The same applies to inputs.verbose, inputs.dry_run, inputs.forge, inputs.backend, inputs.registry, inputs.manifest_path and inputs.project_manifest, and to `if [[ -z "${{ inputs.command }}" || "${{ inputs.command }}" == "release-pr" ]]` (lines 163 and 190). Double quotes do not stop a value containing `"` or `$(...)` from running commands. Fix: map each input to an env var and reference it as "$VAR".

Locations:

- `action.yml:98`
- `action.yml:163`
- `action.yml:190`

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
index 9588962..4984763 100644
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
+        if [[ -n "${INPUT_CONFIG}" ]]
         then
-            echo "using config from '${{ inputs.config }}'"
+            echo "using config from '${INPUT_CONFIG}'"
             # Use arrays so that inputs can contain spaces
-            CONFIG_PATH=("--config" "${{ inputs.config }}")
+            CONFIG_PATH=("--config" "${INPUT_CONFIG}")
         else
             CONFIG_PATH=()
         fi
 
-        if [[ -n "${{ inputs.verbose }}" ]]
+        if [[ -n "${INPUT_VERBOSE}" ]]
         then
             VERBOSE=("-v")
         else
             VERBOSE=()
         fi
 
-        if [[ -n "${{ inputs.dry_run }}" ]]
+        if [[ -n "${INPUT_DRY_RUN}" ]]
         then
             DRY_RUN=("--dry-run")
         else
             DRY_RUN=()
         fi
 
-        if [[ -n "${{ inputs.token }}" ]]
+        if [[ -n "${INPUT_TOKEN}" ]]
         then
             echo "using custom registry token'"
-            TOKEN=("--token" "${{ inputs.token }}")
+            TOKEN=("--token" "${INPUT_TOKEN}")
         else
             TOKEN=()
         fi
 
-        if [[ -n "${{ inputs.forge }}" ]]
+        if [[ -n "${INPUT_FORGE}" ]]
         then
-          echo "Using forge '${{ inputs.forge }}'"
-          FORGE=("--forge" "${{ inputs.forge }}")
-        elif [[ -n "${{ inputs.backend }}" ]]
+          echo "Using forge '${INPUT_FORGE}'"
+          FORGE=("--forge" "${INPUT_FORGE}")
+        elif [[ -n "${INPUT_BACKEND}" ]]
         then
           echo "'backend' input is supported for backward compatibility. Use 'forge' instead."
-          echo "Using forge '${{ inputs.backend }}'"
-          FORGE=("--forge" "${{ inputs.backend }}")
+          echo "Using forge '${INPUT_BACKEND}'"
+          FORGE=("--forge" "${INPUT_BACKEND}")
         else
           echo "Using forge 'github'"
           FORGE=("--forge" "github")
         fi
 
-        if [[ -n "${{ inputs.registry }}" ]]
+        if [[ -n "${INPUT_REGISTRY}" ]]
         then
-            echo "using registry '${{ inputs.registry }}'"
-            ALT_REGISTRY=("--registry" "${{ inputs.registry }}")
+            echo "using registry '${INPUT_REGISTRY}'"
+            ALT_REGISTRY=("--registry" "${INPUT_REGISTRY}")
         else
             ALT_REGISTRY=()
         fi
 
-        if [[ -n "${{ inputs.manifest_path }}" ]]
+        if [[ -n "${INPUT_MANIFEST_PATH}" ]]
         then
-            echo "using manifest path '${{ inputs.manifest_path }}'"
-            MANIFEST_PATH=("--manifest-path" "${{ inputs.manifest_path }}")
-        elif [[ -n "${{ inputs.project_manifest }}" ]]
+            echo "using manifest path '${INPUT_MANIFEST_PATH}'"
+            MANIFEST_PATH=("--manifest-path" "${INPUT_MANIFEST_PATH}")
+        elif [[ -n "${INPUT_PROJECT_MANIFEST}
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

Moved inputs.version into env (RELEASE_PLZ_VERSION) for the 'Install release-plz' step and used "release-plz@${RELEASE_PLZ_VERSION}". In the 'Run release-plz' step, mapped config, verbose, dry_run, token, forge, backend, registry, manifest_path, project_manifest and command to INPUT_* env vars and replaced every inline ${{ }} in the script with the double-quoted variable. This re-applies the previous harden's patch. The script still builds the same arrays, so release-plz gets the same arguments as before. Actions were already pinned to commit SHAs.

### Iteration 2

**Fixes applied:** github-env-injection, script-injection

**Notes:**

Both findings are fixed in hardened/action/action.yml, in the 'Run release-plz' step. Nothing was run or tested.

- github-env-injection: the prs, pr and releases values now pass through printf '%s' ... | tr -d '\n\r' before they are written to $GITHUB_OUTPUT. jq -c already prints each value on one line, so the outputs should come out the same.
- script-injection: $release_output is now quoted in the jq call, so the shell no longer splits it or expands glob characters in it.

The JSON parsing and the length checks that follow are unchanged and still use the original variables.

