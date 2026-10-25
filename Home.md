<html><head></head><body><h1><span>Rhema</span></h1><p><strong><span>Rhema</span></strong><span> is the question-grammar language of the RHM project (</span><em><span>Reversible Hierarchical Mathesis</span></em><span>). A </span><code><span>.rhm</span></code><span> file describes a type of mathematics question as an attribute grammar: inherited budgets set the difficulty, synthesized attributes compute the answer. A file can also describe a whole assignment. The </span><code><span>rhema</span></code><span> command checks a file and generates WeBWorK PG, the same paper every time for the same assignment.</span></p><h2><span>The name</span></h2><p><strong><span>RHM</span></strong><span> stands for </span><em><span>Reversible Hierarchical Mathesis</span></em><span>, with the motto </span><em><span>Regula · Hierarchia · Mathesis</span></em><span>:</span></p><ul><li><p><strong><span>Reversible</span></strong><span>: a parser reads text into a tree; RHM runs that direction backwards. It builds the tree first and writes the question from it, so the question and its answer are two readings of one object and always agree. The first version did this literally, by running the Menhir parser's grammar in reverse; the letters R-H-M are, fittingly, </span><em><span>Menhir</span></em><span> read backwards without its vowels.</span></p></li><li><p><strong><span>Hierarchical</span></strong><span>: questions are trees of productions, difficulty is a budget passed down the tree, results are computed back up it, and grammars compose into assignments by import.</span></p></li><li><p><strong><span>Mathesis</span></strong><span>: after Leibniz's </span><em><span>mathesis universalis</span></em><span>, a universal method of reasoning by calculation; here, a method for producing mathematics questions by rule.</span></p></li></ul><p><strong><span>Rhema</span></strong><span> (Greek ῥῆμα, </span><em><span>that which is said, an utterance</span></em><span>) is the name of the language. Its letters sit inside RHM, and it names what a grammar does: it says a question. Files end in </span><code><span>.rhm</span></code><span>; the compiler is </span><code><span>rhema</span></code><span>.</span></p><h2><span>Install</span></h2><pre><code><span>opam install rhema</span></code></pre><p><span>Until the package is in the opam repository:</span></p><pre><code><span>opam pin add rhema https://github.com/Project-RHM/Project-RHM.git#v0.1.1 --subpath generator</span></code></pre><h2><span>Thirty seconds</span></h2><p><span>Write </span><code><span>quiz.rhm</span></code><span> in any directory:</span></p><pre><code><span>import "calculus.rhm" as calc
import "boolean.rhm" as bool

set quiz {
  part "Calculus"
    3 of calc.derivative(cost ~ 6 spread 2 low 2)
    1 of calc.integral(cost = 5)
  part "Logic"
    3 of bool.main(cost in {8, 10, 12})
  distinct
  ordered
}</span></code></pre><p><span>Then:</span></p><pre><code><span>rhema check quiz.rhm                 # file:line:col: error: ... or OK
rhema run quiz.rhm --run quiz        # see the questions and answers
rhema quiz.rhm --run quiz -o quiz.pg # compile to WeBWorK PG</span></code></pre><p><code><span>rhema list FILE</span></code><span> shows what a file declares; </span><code><span>rhema doc</span></code><span> lists the builtin functions.</span></p><h2><span>Documentation</span></h2>
Topic | Document
-- | --
The language, construct by construct | RHEMA_LANGUAGE_GUIDE.md
include, import, named questions, sets, contexts, blanks | RHEMA_LANGUAGE_EXTENSIONS.md (中文)
Every question type in the library | QUESTION_TYPES.md (中文)
How difficulty is controlled | DIFFICULTY_BUDGET.md (中文)
Design of the module layer | RHEMA_MODULES_DESIGN.md
Releases and changes | CHANGELOG.md, RELEASING.md

<h2><span>The library</span></h2><p><span>24 question grammars, installed with the command: arithmetic, linear equations, polynomials (expand, factor), calculus (derivatives, integrals), propositional logic (evaluation, equivalence laws, tautologies, model counting), sets, vectors, complex numbers, sequences, and linear algebra (matrix expressions, determinants, inverses, linear systems). </span><code><span>import</span></code><span> any of them from your own file without a path.</span></p><h2><span>Repository layout</span></h2><ul><li><p><code><span>generator/rhema/</span></code><span> — the compiler (</span><code><span>lib</span></code><span>, </span><code><span>bin</span></code><span>, </span><code><span>test</span></code><span>)</span></p></li><li><p><code><span>generator/stdlib/</span></code><span> — the library grammars</span></p></li><li><p><code><span>generator/grammars/</span></code><span> — your own grammars when you use the web editor</span></p></li><li><p><code><span>app.py</span></code><span>, </span><code><span>templates/</span></code><span> — the Flask web interface</span></p></li></ul><h2><span>Authors</span></h2><p><span>Jingming Zhang, Jiaming Lei, Xiaobo Huang, Jiesen Long, Zhiyuan Li.</span></p><p><strong><span>Affiliation:</span></strong><span> </span><a href="https://www.bnbu.edu.cn/"><span>Beijing Normal-Hong Kong Baptist University (BNBU)</span></a></p><p><strong><span>License:</span></strong><span> MIT</span></p></body></html># Rhema

**Rhema** is the question-grammar language of the RHM project (*Reversible Hierarchical Mathesis*). A `.rhm` file describes a type of mathematics question as an attribute grammar: inherited budgets set the difficulty, synthesized attributes compute the answer. A file can also describe a whole assignment. The `rhema` command checks a file and generates WeBWorK PG, the same paper every time for the same assignment.

## The name

**RHM** stands for *Reversible Hierarchical Mathesis*, with the motto *Regula · Hierarchia · Mathesis*:

- **Reversible**: a parser reads text into a tree; RHM runs that direction backwards. It builds the tree first and writes the question from it, so the question and its answer are two readings of one object and always agree. The first version did this literally, by running the Menhir parser's grammar in reverse; the letters R-H-M are, fittingly, *Menhir* read backwards without its vowels.
- **Hierarchical**: questions are trees of productions, difficulty is a budget passed down the tree, results are computed back up it, and grammars compose into assignments by import.
- **Mathesis**: after Leibniz's *mathesis universalis*, a universal method of reasoning by calculation; here, a method for producing mathematics questions by rule.

**Rhema** (Greek ῥῆμα, *that which is said, an utterance*) is the name of the language. Its letters sit inside RHM, and it names what a grammar does: it says a question. Files end in `.rhm`; the compiler is `rhema`.

## Install

```bash
opam install rhema
```

Until the package is in the opam repository:

```bash
opam pin add rhema https://github.com/Project-RHM/Project-RHM.git#v0.1.1 --subpath generator
```

## Thirty seconds

Write `quiz.rhm` in any directory:

```text
import "calculus.rhm" as calc
import "boolean.rhm" as bool

set quiz {
  part "Calculus"
    3 of calc.derivative(cost ~ 6 spread 2 low 2)
    1 of calc.integral(cost = 5)
  part "Logic"
    3 of bool.main(cost in {8, 10, 12})
  distinct
  ordered
}
```

Then:

```bash
rhema check quiz.rhm                 # file:line:col: error: ... or OK
rhema run quiz.rhm --run quiz        # see the questions and answers
rhema quiz.rhm --run quiz -o quiz.pg # compile to WeBWorK PG
```

`rhema list FILE` shows what a file declares; `rhema doc` lists the builtin functions.

## Documentation

| Topic | Document |
|---|---|
| The language, construct by construct | [[RHEMA_LANGUAGE_GUIDE.md](https://github.com/Project-RHM/Project-RHM/blob/main/RHEMA_LANGUAGE_GUIDE.md)](https://github.com/Project-RHM/Project-RHM/blob/main/RHEMA_LANGUAGE_GUIDE.md) |
| include, import, named questions, sets, contexts, blanks | [[RHEMA_LANGUAGE_EXTENSIONS.md](https://github.com/Project-RHM/Project-RHM/blob/main/RHEMA_LANGUAGE_EXTENSIONS.md)](https://github.com/Project-RHM/Project-RHM/blob/main/RHEMA_LANGUAGE_EXTENSIONS.md) ([[中文](https://github.com/Project-RHM/Project-RHM/blob/main/RHEMA_LANGUAGE_EXTENSIONS.zh.md)](https://github.com/Project-RHM/Project-RHM/blob/main/RHEMA_LANGUAGE_EXTENSIONS.zh.md)) |
| Every question type in the library | [[QUESTION_TYPES.md](https://github.com/Project-RHM/Project-RHM/blob/main/QUESTION_TYPES.md)](https://github.com/Project-RHM/Project-RHM/blob/main/QUESTION_TYPES.md) ([[中文](https://github.com/Project-RHM/Project-RHM/blob/main/QUESTION_TYPES.zh.md)](https://github.com/Project-RHM/Project-RHM/blob/main/QUESTION_TYPES.zh.md)) |
| How difficulty is controlled | [[DIFFICULTY_BUDGET.md](https://github.com/Project-RHM/Project-RHM/blob/main/DIFFICULTY_BUDGET.md)](https://github.com/Project-RHM/Project-RHM/blob/main/DIFFICULTY_BUDGET.md) ([[中文](https://github.com/Project-RHM/Project-RHM/blob/main/DIFFICULTY_BUDGET.zh.md)](https://github.com/Project-RHM/Project-RHM/blob/main/DIFFICULTY_BUDGET.zh.md)) |
| Design of the module layer | [[RHEMA_MODULES_DESIGN.md](https://github.com/Project-RHM/Project-RHM/blob/main/RHEMA_MODULES_DESIGN.md)](https://github.com/Project-RHM/Project-RHM/blob/main/RHEMA_MODULES_DESIGN.md) |
| Releases and changes | [[CHANGELOG.md](https://github.com/Project-RHM/Project-RHM/blob/main/CHANGELOG.md)](https://github.com/Project-RHM/Project-RHM/blob/main/CHANGELOG.md), [[RELEASING.md](https://github.com/Project-RHM/Project-RHM/blob/main/RELEASING.md)](https://github.com/Project-RHM/Project-RHM/blob/main/RELEASING.md) |

## The library

24 question grammars, installed with the command: arithmetic, linear equations, polynomials (expand, factor), calculus (derivatives, integrals), propositional logic (evaluation, equivalence laws, tautologies, model counting), sets, vectors, complex numbers, sequences, and linear algebra (matrix expressions, determinants, inverses, linear systems). `import` any of them from your own file without a path.

## Repository layout

- `generator/rhema/` — the compiler (`lib`, `bin`, `test`)
- `generator/stdlib/` — the library grammars
- `generator/grammars/` — your own grammars when you use the web editor
- `app.py`, `templates/` — the Flask web interface

## Authors

Jingming Zhang, Jiaming Lei, Xiaobo Huang, Jiesen Long, Zhiyuan Li.

**Affiliation:** [[Beijing Normal-Hong Kong Baptist University (BNBU)](https://www.bnbu.edu.cn/)](https://www.bnbu.edu.cn/)

**License:** MIT