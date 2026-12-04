# Lean formalization link in the acknowledgements

Read the acknowledgements in full and checked their position between the Introduction and Contents. The final paragraph now names the public Lean 4 formalization, its statement map and its build cache. The linked repository and its `build-cache` branch were verified at source commit `701af0c3` and cache commit `be700d73`.

`make check`, `make audit` and `make build` passed. The writing audit reported zero errors and 81 existing advisory warnings. The final LaTeX log reported no unresolved citations or references. The 951-page PDF differs in extracted text from the prior release on physical page 8 only. The affected page, printed page x, was reread and visually checked. Its link annotation targets `https://github.com/MingchenXia/FPT-lean`.

At the author's request, deleted the second sentence of the final paragraph. The three checks passed again. The rebuilt PDF still has 951 pages. Inspected printed page x and verified that it is the only page with changed extracted text and that the repository link still resolves to the same URL.
