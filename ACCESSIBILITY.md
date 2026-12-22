# Accessibility

VirtIOForge consists of PowerShell scripts without a graphical interface. They run in any PowerShell
console.

## Using it

- **Input:** all options are parameters.
- **Prompts:** the only question is the confirmation for `-AllowTestSigned`; `-Force` answers it.
- **Color:** only that warning is yellow, and it also starts with the word "WARNING".

## Known limitations

- **Long runs:** preparing an ISO takes a while; the progress is shown only as text lines.
- **Diagrams:** the documentation contains Mermaid diagrams, which screen readers may not read in a useful
  way. If the text around a diagram does not say the same, please report it.
- **Language:** messages and documentation are in English only.

## Reporting a barrier

If something in VirtIOForge for Windows or its documentation is hard or impossible for you to use, please open a
[bug report](https://github.com/motwok/VirtIOForge4Windows/issues/new?template=bug_report.yml). You do not need to
tell anything about a disability. Helpful, as far as you can:

- what you wanted to do and what happened instead
- the version of VirtIOForge for Windows and your operating system
- the assistive technology you use, if any, and its version

Screenshots and recordings are optional. If a required field of the form does not fit, write "n/a".

Reports get the
[`accessibility`](https://github.com/motwok/VirtIOForge4Windows/issues?q=is%3Aissue+label%3Aaccessibility) label. If
there is a workaround, it is posted in the issue. This is a single-maintainer project, so there is no
promised time for a fix.

## Tested environments

No test with a screen reader, a braille display or keyboard-only use has been done so far, and no
conformance with a standard such as WCAG is claimed. Reports about what works and what does not are
welcome.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). For changes to output or documentation:

- Output stays readable as plain text, line by line, without color, animation or redrawing.
- Every prompt has a parameter that answers it, and color is never the only sign.
- Images get an alternative text (an empty one if they are only decoration), and a diagram is also
  explained in the text.

## Maintenance

The maintainer ([@motwok](https://github.com/motwok)) keeps this page up to date. If something here is
wrong or missing, please open an issue.
