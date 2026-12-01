# CLAUDE.md

## Figures

`Tools/QiskitFigures` is a local Swift package (see its `README.md`). Its `QiskitFigures` library lists the figures
(`Figures.all`, `Figures.named(_:)`), and the playground pages can show them. Its `ExportFigures`
executable writes them as PNG and PDF, because `writePNG`/`writePDF` fail inside a playground
(Xcode 27.2, libcups load error). To add a figure, add an entry in `BlochFigures.swift`,
`ChartFigures.swift` or `TensorFigures.swift`. Run
`swift run --package-path Tools/QiskitFigures ExportFigures [--list] [--out <folder>] [--format png|pdf|both] [name-or-group ...]`;
the default folder is `~/Documents/QiskitFigures`.
