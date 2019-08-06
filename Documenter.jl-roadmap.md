## Document build pipeline

Documenter builds the document in a step-by-step fashion,
each step being a stage of the build pipeline.
The pipeline currently is quite monolithic and not very flexible.

To modularize the code more the pipeline should be broken up into well-defined
phases:

![roadmap-pipeline.svg](https://juliadocs.github.io/Documenter.jl/static/roadmap-pipeline.svg)

The various steps are:

* **Parse.** Read and verify the user configuration. Read and parse all the input
  Markdown files.

  The output of this stage should be a `DocumentDefinition` object,
  which contains all the data structures that define the document
  and can be used for further processing.

  The idea is that this step should be as lightweight as possible, so that
  you would not have to run the whole Documenter machinery to, say, run the doctests.

* **Expand.**
  This is where most of Documenter magic happens -- expanding all the different blocks,
  resolving cross-references etc.

  This stage should produce a doctree object (see ["Unified doctree"](#unified-doctree))
  which should contain _all_ the information necessary to build a document.

* **Render.**
  Take the doctree from the "Expand" step and turn it into something readable (e.g.
  a set of HTML pages or a PDF).

  "Ext. render" stands for "external rendering", which is a step for some renderers
  (e.g. calling `mkdocs` for MkDocs or `pdflatex` for LaTeX).
  This would not actually be a separate step (i.e. it is up the the rendering module
  to perform this step), but if feels a bit like a separate step.

  It should be easy for people to implement their own rendering modules.

* **Install.**
  Take the rendered output and deploy / install it somewhere.
  Documenter would support deployment to `gh-pages` out of the box, just as it does now.

  Some API could be defined here so that people could write their own install phases.

* **Doctest.**
  Would take the `DocumentDefinition` from the "Parse" step, look for the `jldoctest`
  blocks in the Markdown pages and docstrings, and run them.



Currently [`makedocs`](https://juliadocs.github.io/Documenter.jl/latest/lib/public/#Documenter.makedocs) does parse+expand+render.
[`deploydocs`](https://juliadocs.github.io/Documenter.jl/latest/lib/public/#Documenter.deploydocs) does ext.render+install.


## Unified doctree

There should be a tree-like data structure that can represent the whole document.
It should be a well-defined, documented and considered to be a part of the API.
It should not assume any particular output format, but rather conceptually represent
a document in an abstract way.

The benefit is that the various rendering modules, including external packages,
could then just take this single data structure as input and render it.
It could even be written stored on disk as an e.g. XML document.

It would become easier to render multiple output formats, since something
like the following diagram becomes possible, whereas currently Documenter
builds are strictly linear and specific to a particular output format.

![roadmap-pipeline-example.svg](https://juliadocs.github.io/Documenter.jl/static/roadmap-pipeline-example.svg)

Some work was done in [#184](https://github.com/JuliaDocs/Documenter.jl/pull/184).


## Define a public versioned API

Currently, strictly speaking, only the `makedocs` and `deploydocs` functions
are part of the public, exported API that is subject to semantic versioning.

However, because of the way Documenter gets used and expanded by the users,
there are other parts of Documenter that should also be considered to be part
of the public API.
It is important to document these so that the users would know what they could
modify without having to worrying about future Documenter versions breaking things.

The public API should consist of:

* User facing Julia API (`makedocs` etc)
* Some internal APIs (e.g. so it would be possible to implement additional output formats in separate packages). E.g. the "Unified doctree".
* Structure of the HTML output (so that users could maintain their own CSS and JavaScript).

## Output formats

Core Documenter should only contain the native HTML in the future.
LaTeX and Markdown should move into separate packages (DocumenterLaTeX, DocumenterMarkdown).

Documenter should define a proper API so that additional output formats could
be implemented in packages.
This is where the unified doctree comes in.

As additional output formats, people have [talked about EPUB](https://discourse.julialang.org/t/documentation-formats-epub-mobi-pdf/7700).

_Note: The LaTeX output of Documenter could not be tested on Travis because the builds
were taking too long. Having it in a separate package might alleviate this problem._

## New API for the user

Command-line based interface. Brought up in [#75](https://github.com/JuliaDocs/Documenter.jl/issues/75).

The user can run doctests as part of the normal test suite:

```sh
$ julia docs/make.jl doctest
```

You could easily pick e.g. output formats:

```sh
$ julia docs/make.jl build --latex
```

It would also leave the door open for future features, such as [watch and build (#11)](https://github.com/JuliaDocs/Documenter.jl/issues/11),
with a MkDocs-like interface:

```sh
$ julia docs/make.jl serve
```

Some more speculation [in this gist](https://gist.github.com/mortenpi/31f9d38fb6c7bc5d858ac5b86c4fb039).

## Decoupling from packages

While Documenter chiefly gets used to build the documentation of a particular
Julia package, its design should not assume that this is how it always gets used.
The design of the package should be agnostic to this,
which in turn would make it easier and more natural to use Documenter for building
other kinds of documents:

* Building package landing pages that are not tied to a specific version.
* Building organization pages.
* Building whatever other pages that would benefit from Julia integration.
* Simple README.md builds.

All the features and shorthand APIs that are useful for package documentation
would, of course, still remain.


## Use Travis "Build Stages"

The documentation building and deployment should be done in a separate
[Travis Build Stage](https://docs.travis-ci.com/user/build-stages/).
Documenter (and DocStringExtensions) should switch over as a proof of concept
and the Documenter's documentation should be updated.
A Build Stage should be the default recommendation for users.

The updated pipeline will be helpful here. The main pipeline can run
in a separate build stage once tests pass, whereas parse+doctest can run
as part of the test suite with relatively little overhead.

There is a simple Build Stage setup for Documenter on a separate branch ([mortenpi/Documenter.jl:`build-stages`](https://github.com/mortenpi/Documenter.jl/tree/build-stages)).

Related issue: [#527](https://github.com/JuliaDocs/Documenter.jl/issues/527)
