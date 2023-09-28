# env-highlight-simplezigzag package

Creates a box environment

![Screenshot](screenshot.png)

## Install package
Put the `env-highlight-simplezigzag.sty` file in any of these locations

* Put the `env-highlight-simplezigzag.sty` file in the same path of main tex file, or.
* Execute the commmand:

		kpsewhich -var-value=TEXMFHOME

    and this returns the path of local tex files. By example, if returns 

		/home/username/texmf

    then, put the `env-highlight-simplezigzag.sty` file in the directory.

		/home/username/texmf/tex/latex/env-highlight-simplezigzag/env-highlight-simplezigzag.sty

## Load the package

To load the package use the next command in the preamble of main tex document.

	\usepackage{env-highlight-simplezigzag}

The command `usepackage` find the `env-highlight-simplezigzag.sty` file in the directories listed in the last section.
By other side, if we locate the `env-highlight-simplezigzag.sty` file in `/some/path`, 
the we can load the package using the next command.

	\usepackage{/some/path/env-highlight-simplezigzag}


