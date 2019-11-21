# Notes from the Show and Tell

## Jupinx

Organically grew over time.

python.quantecon.org

- integrated testing, PDFs, etc
- end product is still missing some things but in general pretty happy with the result
- Basic features
    - Everything is text-based and version controlled and this is crucial
- limitations of the system
    - Everything is based on text source files, which means that there are many intermediate steps to explore and debug the code. E.g. rST -> notebook -> explore and run cells -> back to rST -> re-execute all of it.
    - Often you then edit the notebook and you've accidentally edited an intermediate file.
    - There are lots edge-cases that have been coded into the build system (execution, testing, etc weren't imagined at the start but were built in later)
    - Full clean build takes a long time, so how can we more efficiently manage the execution process? How can we only execute code once and then produce multiple kinds of outputs?
- Thought about the book as a documentation project at first which is why they started w/ Sphinx
- Wanted more theming and customization, and also wanted to be able to provide all of the final content as Jupyter Notebooks
    - That led to sphinxcontrib-jupyter
- QuantEcon is:
    - sphinxcontrib-jupyter
    - jupinx - A CLI to manage sphinxcontrib-jupyter and customize it. Relatively new, primarily a means of more easily customizing sphinx.
        - Uses Sphinx for the building, cacheing, etc
- Once they had the notebook format as outputs, they started using them more for the execution itself
- Parts of their build system parse the notebooks for relative links / references / etc and replace them with web locations.
- Build multiple kinds of notebooks - some that include tests, others that are meant for readers to download w/o tests
- Use Dask for paralellizing the build system

## QIIME

- Intro to applied bioinformatics
- Lectures were originally in ipython notebooks, posted to github
- Over time, looked more "like a book"
- This made it more inconvenient to write and keep track of
    - Editing all of that txt in a jupyter notebook became cumbersome
- Decided to convert all the source content to markdown
    - Used the `ipymd` project for this
    - Did all the editing in markdown, and viewed the notebooks through a Jupyter interface
    - Allows you to quickly jump back and forth between a markdown file and a notebook because there's a two-way sync between them
- Multiple outputs types from markdown
    - Static HTML
    - Notebooks (e.g. added links to Binder automatically)
- Build system
    - Not generally meant for public consumption
    - Mostly just built around the QIIME book use-case
    - Think a good approach might be to scrape out useful pieces from this build system
    - One step of the content markdown -> markdown with extra HTMl for cross refs etc -> jupyter notebooks -> html
- Editing buttons are a cool feature
    - Edit links - take you to the markdown representation of the notebook inside the GitHub repository for the file in the "edit" window and make a pull request if they wish.
    - lots of students will make edits to the books as they're reading by clicking the "edit" button
    - Students get participation points etc if you make PRs against the book
- They allow for cross linking
    - They have a pre-processing step for first parsing all of the notebooks
    - Use the commonmark python module to create a syntax tree of each notebook
    - They use this to generate cross-references, document headers, etc
    - Have `<link src='hash' />` syntax for linking to things
    - Also use the syntax tree to determine section numbers etc
- Weren't really interested in producing PDFs