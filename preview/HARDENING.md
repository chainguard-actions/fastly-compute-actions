<!-- markdownlint-disable -->

# Hardening Report: fastly--compute-actions--preview/v14

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fastly--compute-actions--preview/v14** was hardened automatically. 13 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step references an action by a mutable tag instead of a 40-character commit SHA: `uses: fastly/compute-actions/setup@v14`.

Locations:

- `action.yml:30`

### script-injection (severity: high)

(a) An expression is placed directly in the run script: `echo "SERVICE_NAME=$(yq '.name' fastly.toml)-${{ github.event.number }}" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yml:42`

### script-injection (severity: high)

(a) Expressions are placed directly in the run script: `fastly service delete --quiet --service-name ${{ steps.service-name.outputs.SERVICE_NAME }} --force --token ${{ inputs.fastly-api-token }} || true`. The service name comes partly from the yq output of the repo-controlled fastly.toml.

Locations:

- `action.yml:48`

### script-injection (severity: high)

(a) Expressions are placed directly in the run script: `fastly compute publish --verbose -i --token ${{ inputs.fastly-api-token }} --service-name ${{ steps.service-name.outputs.SERVICE_NAME }}`.

Locations:

- `action.yml:57`

### script-injection (severity: high)

(a) Expressions are placed directly in the run script: `fastly service domain list ... --service-name="${{ steps.service-name.outputs.SERVICE_NAME }}" --token ${{ inputs.fastly-api-token }} | jq -r '.[0].Name'`.

Locations:

- `action.yml:65`

### script-injection (severity: high)

(a) Expressions are placed directly in the run script: `echo "DOMAIN=$(fastly service domain list ... --service-name="${{ steps.service-name.outputs.SERVICE_NAME }}" --token ${{ inputs.fastly-api-token }} | jq -r '.[0].Name')" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yml:75`

### script-injection (severity: high)

(a) An expression is placed directly in the run script: `echo 'This pull-request has been deployed to Fastly and is available at <https://${{ steps.domain.outputs.DOMAIN }}> 🚀' >> $GITHUB_STEP_SUMMARY`.

Locations:

- `action.yml:83`

### github-env-injection (severity: high)

The step writes a value built from github.event.number and the yq output of the repo-controlled fastly.toml to $GITHUB_OUTPUT (SERVICE_NAME=...) without first running the `printf '%s' ... | tr -d '\n\r'` sanitization.

Locations:

- `action.yml:42`

### github-env-injection (severity: high)

The step writes a value to $GITHUB_OUTPUT (DOMAIN=...) without sanitization. The value is Fastly CLI output, and the command is built from steps.service-name.outputs.SERVICE_NAME and inputs.fastly-api-token.

Locations:

- `action.yml:75`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fastly-api-token }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:49`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fastly-api-token }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:57`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fastly-api-token }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:66`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fastly-api-token }}" appears directly in run: block of step "Set domain"; move to env: map

Locations:

- `action.yml:76`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, static-inline-injection

**Notes:**

Pinned fastly/compute-actions/setup to a25cf83ef5c19ef7d86f1eebffcd8f6c02ddc786 (v14). Moved all ${{ }} expressions in run: blocks (event number, service name, API token, domain) into env: and referenced them as quoted shell variables. The SERVICE_NAME and DOMAIN values now have newlines and carriage returns stripped with tr -d '\n\r' before they are written to GITHUB_OUTPUT. Upstream ran those commands inside echo, so a failure never stopped the step; adding '|| true' to the captures keeps that behaviour.

