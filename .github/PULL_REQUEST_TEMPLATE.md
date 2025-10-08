<!--
Thank you for your contribution! Please complete the sections below
to help us review and merge changes efficiently.
-->

# Pull Request Template (Helm Charts)

## Summary

Provide a brief description of the changes and the motivation.

## Type of Change

- [ ] New chart
- [ ] Bug fix
- [ ] Feature
- [ ] Documentation
- [ ] Chore/Refactor
- [ ] CI/Build

## Charts Affected

List the chart(s) impacted (paths or names) and a short note:

- `charts/<chart-name>` — what changed?

## Helm Checklist

- [ ] Bumped `version` in `Chart.yaml` following SemVer
- [ ] Updated `appVersion` in `Chart.yaml` if applicable
- [ ] Updated `README.md` with any new/changed values or usage
- [ ] Updated `values.yaml` defaults as needed
- [ ] Updated `values.schema.json` (if present)
- [ ] `helm lint` passes locally
- [ ] Tested fresh install: `helm upgrade --install`
- [ ] Tested upgrade from previous chart version
- [ ] Breaking changes documented with clear migration steps

## Breaking Changes

- [ ] Yes
- [ ] No

If yes, describe the breaking changes and provide migration guidance.

## How to Test

Describe how reviewers can validate the change locally. Include commands and expected outcomes.

Example commands:

```sh
# Lint the chart
helm lint charts/<chart-name>

# Fresh install
helm upgrade --install <release> charts/<chart-name> \
  -n <namespace> --create-namespace

# Upgrade with custom values
helm upgrade <release> charts/<chart-name> \
  -n <namespace> -f ./path/to/custom-values.yaml
```

## Linked Issues

Reference related issues/PRs and use keywords like `Closes #123`.

## Additional Notes

Add any extra context, screenshots, or considerations for maintainers.