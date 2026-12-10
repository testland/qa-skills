# SBOM-diff CI workflows

Full GitHub Actions workflows for the SBOM-diff step of `syft-generation`. The SKILL.md spine
keeps the minimal `jq` gate; the complete CI-gate job, the allowlist pattern,
and the nightly drift-detection workflow live here.

## CI gate on net-new components

```yaml
- name: SBOM diff gate
  run: |
    ADDED=$(jq '.added | length' diff-result.json)
    echo "Net-new components: $ADDED"
    if [ "$ADDED" -gt "0" ]; then
      echo "::error::Net-new components detected. Review diff-result.json."
      jq '.added' diff-result.json
      exit 1
    fi
```

To allow a pre-approved set of additions (a known intentional dependency
upgrade), maintain an allowlist and subtract matches before the count check:

```bash
UNAPPROVED=$(jq --rawfile allow allowlist.txt \
  '[.added[] | select(.name as $n | $allow | test($n) | not)] | length' \
  diff-result.json)
```

Adjust the gate threshold and allowlist policy to the team's change-control
requirements; the CI step above enforces zero-tolerance as the strictest form.

## Nightly drift detection

For production image monitoring, run a nightly diff against the last
known-good SBOM rather than comparing two build artifacts:

```yaml
jobs:
  sbom-drift:
    runs-on: ubuntu-latest
    schedule:
      - cron: "0 2 * * *"
    steps:
      - name: Generate current SBOM
        run: syft myapp:production -o cyclonedx-json=sbom-current.json

      - name: Read last known-good SBOM
        run: cp .sbom/last-good.json sbom-baseline.json   # committed baseline

      - name: Diff
        run: |
          cyclonedx diff sbom-baseline.json sbom-current.json \
            --component-versions --output-format json \
            > drift-result.json

      - name: Alert on drift
        run: |
          ADDED=$(jq '.added | length' drift-result.json)
          REMOVED=$(jq '.removed | length' drift-result.json)
          if [ "$ADDED" -gt "0" ] || [ "$REMOVED" -gt "0" ]; then
            echo "Supply-chain drift detected"
            cat drift-result.json
            # Pipe to Slack/PagerDuty/JIRA as needed
            exit 1
          fi
```

When a change to the image is intended, update `.sbom/last-good.json` in a
reviewed pull request, so the baseline advances only after a person accepts
the new inventory.
