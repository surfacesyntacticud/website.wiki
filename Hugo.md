# Local installation of the SUD guidelines

If you plan to make significant modifications to the guidelines (adding a new language, adding new pages or many new examples), it is much more easier to have a local installation of the tool producing the final web pages.

For smaller updates and contribution, you can follow the instruction [here](../Home).

## Installation of Hugo

[Hugo](https://gohugo.io) is a static website generator.
This tool is used to compiled the files of this repository into the final website used online.
In you want to produce the website locally, you need to install the tool.

Visit the [Install Hugo](https://gohugo.io/getting-started/installing/) page for local installation.
On MacOSX, it can be installed with `brew install hugo` for instance.

## Building the web site

The first time, you need to clone the repository, move into the new folder and start hugo with the commands:

```
git clone https://github.com/surfacesyntacticud/guidelines.git
cd guidelines
hugo server
```

Later on, you just have to use the last command `hugo server` from the main `guidelines` folder.

The website should be available on http://localhost:1313/ (it may be a different address given in the output of the command) and it is updated dynamically each time you save your file.

## Modification of the SUD website

The source of the pages being a GitHub repository, the modification are done with the usual git workflow (update, stage, commit, push).

All pages of the website are written with the [markdown syntax](https://gohugo.io/content-management/formats/#learn-markdown) and are stored in the `content` folder: see [here](./Tree) for the organisation of it.

Other static files (like images), should be put in the `static` folder.

:warning: **Please**: do not change or add files outside of these two folders.

### Add a new page

 1. If you want your page to have subpages like `guidelines/u`:
  * build a folder in `content` with the same path `guidelines/u`
  * put the code of the page in this folder with the name `_index.md` (the underscore is needed for Hugo to generate correctly the page).

 1. If you don't want your page to have subpages like `guidelines/deep_features/agent`:
  * put a file `agent.md` in the folder `guidelines/deep_features/`

 3. Add the following header at the top of the `md` page:

```
---
layout: default
title: French SUD Guidelines
src: guidelines/fr/_index.md
---
```

where `layout` must always be `default`; `title` will be used for the top of the new page; `src` can be skipped but if it is given correctly (i.e. with the complete path inside the `content` folder, it will add the `Edit this page` button on the website).

### Draw a dependency graph in a page

With Kirian's [reactive-dep-tree](https://github.com/kirianguiller/reactive-dep-tree), it is possible to draw dependency graphs from CoNLL data in the source page with the following syntax:

```
{{< conll >}}
# text_en = What do you have?
# text = Qu'est ce que tu as ?
1	Qu'	que	PRON	_	_	2	comp:pred	_	Gloss=what
2	est	être	AUX	_	_	0	root	_	Gloss=is
3	ce	ce	PRON	_	_	2	subj@expl	_	Gloss=it
4	que	que	PRON	_	_	6	comp:obj	_	Gloss=that
5	tu	il	PRON	_	_	6	subj	_	Gloss=you
6	as	avoir	VERB	_	_	2	comp:cleft	_	Gloss=have
7	?	?	PUNCT	_	_	2	punct	_	_
{{< /conll >}}
```

:warning::warning: The columns must be separated with a tabulation symbol (`TAB`) and not by spaces.
Unfortunately, several browsers silently convert the `TAB` entered from the keyboard into spaces.
To avoid this problem, you can use copy/paste from existing data with real tabulations (for instance, to add a token, you can copy/paste a existing line and then edit the columns)

Note that you can also copy/paste the `CoNLL` code of an example found on [Grew-match](http://match.grew.fr) (button `CoNLL` above the sentence) or from [ArboratorGrew](https://arborator.github.io/) through `Get CoNLL-U of this tree` in a menu above the graph picture.


If you want a more fine-grained usage of the [reactive-dep-tree](https://github.com/kirianguiller/reactive-dep-tree) tool, you can use the syntax below,
where several parameters may be changed:

```
{{< rawhtml >}}
    <reactive-dep-tree
      interactive="true"
      shown-metas="text_en"
      shown-features="UPOS,LEMMA,FEATS.Tense,FEATS.VerbForm,FEATS.Number,FEATS.Person,MISC.Gloss"
      hidden-features="XPOS"
      conll="
      # text_en = What do you have?
      # text = Qu'est ce que tu as ?
      1	Qu'	que	PRON	_	_	2	comp:pred	_	Gloss=what
      2	est	être	AUX	_	_	0	root	_	Gloss=is
      3	ce	ce	PRON	_	_	2	subj@expl	_	Gloss=it
      4	que	que	PRON	_	_	6	comp:obj	_	Gloss=that
      5	tu	il	PRON	_	_	6	subj	_	Gloss=you
      6	as	avoir	VERB	_	_	2	comp:cleft	_	Gloss=have
      7	?	?	PUNCT	_	_	2	punct	_	_
      "
    ></reactive-dep-tree>
{{< /rawhtml >}}
```
