# Open-Source Workflow Notes

## 1. HTML Validation

Use the W3C Nu HTML Checker to identify HTML validation errors.

- Check the reported line numbers.
- Understand each error before fixing it.
- Validate the updated HTML again.

## 2. Accessibility (a11y)

- Use semantic HTML elements.
- Provide accessible names for interactive elements.
- Check that ARIA attributes are valid.
- Test keyboard navigation.

## 3. Linting

Linting helps identify code quality and formatting issues.

```bash
npm run lint
```

Tools used in FindMyGSoC:
- ESLint
- Stylelint
- HTMLHint

## 4. Testing

Run automated tests before submitting a pull request.

```bash
npm test
```

Read the test results and investigate any failures.

## 5. Before Submitting a PR

- [ ] Understand every changed line.
- [ ] Review changes using git diff.
- [ ] Run the available lint checks.
- [ ] Run the available tests.
- [ ] Keep changes within the issue scope.
- [ ] Write a clear PR description.

## 6. Lessons from PR #2158

- Fixed HTML validation and ARIA accessibility errors.
- Addressed maintainer review feedback.
- Verified lint checks and automated tests.
- Successfully merged the contribution.

[View merged PR #2158](https://github.com/S3DFX-CYBER/FindMyGSoC/pull/2158)
