---
description: Conventions for README and public-facing Markdown docs in PHP libraries.
paths:
    - "README.md"
    - "docs/**/*.md"
---

# Documentation

Conventions for `README.md` and the public-facing Markdown a library ships. PHPDoc rules for
`.php` files live in `php-library-code-style.md`. American English applies everywhere (see the
American English section in `php-library-code-style.md`).

The **canonical bodies** of the non-README repository files (`SECURITY.md`, the issue templates,
the pull request template) are not duplicated here. They live as drop-in assets in the
`tiny-blocks-create` skill, the single source of truth for those files. This rule governs how
the README and any `docs/` Markdown are written. "Required repository files" below lists which
files must exist and points to the skill for their content.

`CONTRIBUTING.md` is centralized at
`https://github.com/tiny-blocks/.github/blob/main/CONTRIBUTING.md`. Each library's README and
pull request template link to that location. No local `CONTRIBUTING.md` is created per library.

## Pre-output checklist

Verify every item before producing any Markdown documentation. If any item fails, revise before
outputting.

1. README title is `# <LibName>` with spaces between words (`# Building Blocks`, not
   `# BuildingBlocks`).
2. License badge is the only badge. No build, coverage, Packagist, or version badges.
3. Header is followed by an anchor-linked table of contents.
4. Table of contents uses `*` for the sections (H2) and `+` indented by 4 spaces for the classes under
   "How to use" (H3). It lists nothing else: no method (H4) and no FAQ question.
5. Sections appear in the canonical order: Overview, Installation, How to use, FAQ (optional),
   License, Contributing.
6. FAQ exists only for important doubts and for the choice or explanation of an approach, with about
   five questions at most. Skip it entirely when not needed.
7. **Self-contained code examples** are blocks that include any of: a `use` statement, a
   `class`/`enum`/`interface`/`trait`/`function` declaration, or more than 3 lines of executable
   code. Self-contained blocks open with `<?php`, a blank line, `declare(strict_types=1);`, and
   every `use` statement required to compile.
8. **Inline fragment examples** are blocks with at most 3 lines of executable code, no `use`
   statements, and no type declarations. Fragments may omit the prologue.
9. Inline comments in PHP code examples (inside Markdown files) use `#` for single-line.
   Multi-line comments use consecutive `#` lines, all aligned at the same indentation level.
   `//` and `/* */` are not used in examples.
10. Tables hold values only: the cases of an enum, the options of an argument, the columns of a database
    table, the fields of a log entry, comparison rules. A table never lists methods.
11. FAQ entries use the heading format `### NN. <Question>?` with zero-padded numbering
    (`### 01.`, `### 02.`).
12. FAQ bibliographic citations use the format
    `> Author, *Title* (Publisher, Year), Chapter X, "Section Name".`
13. License and Contributing sections each follow the canonical one-line template. The library name
    in the License section is bold.
14. The repository contains the required non-README files listed in "Required repository files",
    each matching its canonical asset in the `tiny-blocks-create` skill.
15. The README describes only what the library does today. It never mentions an earlier version, an
    upgrade, or a change of behavior. No `UPGRADE.md` or `CHANGELOG.md` exists. What changed in a
    release goes in its release notes.
16. In "How to use", every H3 is the exact name of a public class, interface, trait, or enum, and every
    H4 is exactly one method, written `ClassName::methodName`. No topic titles, no title that joins two
    methods, no other kind of heading. Every public method a user can call has its own H4, and every H4
    has a code example.
17. Each exception is explained in the method that raises it. There is no Exceptions topic.
18. The README is succinct: it says each thing once, and links instead of repeating. No benchmark
    numbers, no complexity tables, no comparison with other libraries, no HTML anchors, and no
    justification of the design outside the FAQ.
19. Every example was run, fragments included, and the results shown in the comments are the real ones.
20. The first word of the Overview is the name of the library, and it is the link to its page on the
    documentation site. No other line links that page.

## README

### Structure

The README follows a fixed section order:

1. **Overview**. One or more paragraphs explaining the problem the library solves and its design
   philosophy. Cross-references to related `tiny-blocks` libraries belong here. It opens with the
   name of the library, linked to its page. See "Documentation link" below.
2. **Installation**. Composer command in a code block, with no surrounding prose unless strictly
   necessary.
3. **How to use**. One complete example of the main use, then the public classes, each one with its
   methods. See "How to use" below.
4. **FAQ** (optional). Numbered questions about important doubts and about the choice or explanation
   of an approach.
5. **License**. One-line link to the `LICENSE` file.
6. **Contributing**. One-line link to the centralized `CONTRIBUTING.md` in
   `tiny-blocks/.github`.

### Header and license badge

The first line is `# <LibName>` followed by a blank line and the license badge:

```markdown
# Outbox

[![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/tiny-blocks/<lib-name>/blob/main/LICENSE)
```

Replace `<lib-name>` with the library's repository name. The badge is the only badge in the
document.

### Documentation link

The first sentence of the Overview starts with the name of the library, as written in the title, linked
to its page on the documentation site, and says what the library does. The `homepage` of
`composer.json` is the same address.

```markdown
[Collection](https://tiny-blocks.github.io/collection/) gives arrays, iterators, and generators one immutable and
fluent API to filter, sort, transform, group, compare, and serialize elements.
```

### Table of contents

The table of contents is anchor-linked. It lists the sections (H2) with `*` and, under "How to use", the
classes (H3) with `+` indented by 4 spaces. Methods (H4) and the questions of the FAQ never appear.

```markdown
* [Overview](#overview)
* [Installation](#installation)
* [How to use](#how-to-use)
    + [BigDecimal](#bigdecimal)
    + [RoundingMode](#roundingmode)
* [FAQ](#faq)
* [License](#license)
* [Contributing](#contributing)
```

### How to use

The section opens with one or two sentences and one complete example of the main use, start to end. Then
come the public classes, starting with the one a reader needs first.

**Each H3 is a class**, interface, trait, or enum of the public API, with its exact name. When two of them
have the same name, the last part of the namespace comes first (`Client\Request`, `Server\Request`).
Below the title: what it is, how to construct it when the constructor is public, and what is common to
all its methods, including an exception that all of them raise. The cases of an enum go here, in a table.
A guide that belongs to a class, such as the order of a middleware in the pipeline, also goes here, as
prose. A guide that crosses several classes goes in the FAQ.

**Each H4 is one method**, written `ClassName::methodName`, the way the PHP manual does, for static and
instance methods alike. Two methods never share a heading, and a method is never described only in a
table. The order is the same in every class: the methods that create, that configure or operate, that
read, that compare, and that convert.

An H4 always holds items 1 and 2, and the others only when they apply, in this order:

1. One sentence that starts with a verb and says what the method does ("Returns ...", "Creates ...",
   "Tells whether ..."). A second one says when to use it, if that is not obvious.
2. A short example with its real result in a `#` comment. Prefer an inline fragment that uses names
   already imported by the main example.
3. A table, when an argument has options or the result has cases.
4. The default, limit, or surprise that prevents a mistake. Use bold only when ignoring it loses data
   or opens a security hole.
5. "Raises `Name` when ..." for every exception it raises. The namespace of the exceptions is given once,
   at the start of "How to use".

A method that several classes share through an interface or a trait is explained once, under the
interface or the trait, and each class links it. These have no heading: methods marked `@internal`,
methods that PHP calls on its own (`__toString`, `jsonSerialize`, `getIterator`), and methods that only
implement an interface from outside the library, such as `process` of PSR-15. Say in the H3 which
interface the class implements.

```markdown
### Collection

An immutable list of elements under their keys. It can be read with `foreach`.

#### Collection::createFromEmpty

Creates an eager collection without elements.

...
```

A link to a method shows the same name as its heading: `[Collection::filter](#collectionfilter)`.

### Code examples

Code examples fall into two categories.

**Self-contained examples** include at least one of these: a `use` statement, a
`class`/`enum`/`interface`/`trait`/`function` declaration, or more than 3 lines of executable code.
They open with `<?php`, a blank line, and `declare(strict_types=1);`, and carry every `use`
statement required to compile. A reader can copy the block into a file and run it.

```php
<?php

declare(strict_types=1);

use TinyBlocks\Outbox\DoctrineOutboxRepository;
use TinyBlocks\Outbox\Serialization\PayloadSerializerReflection;
use TinyBlocks\Outbox\Serialization\PayloadSerializers;

# Single-line comments use #.
$repository = new DoctrineOutboxRepository(
    connection: $connection,
    payloadSerializers: PayloadSerializers::createFrom(elements: [
        new PayloadSerializerReflection()
    ])
);
```

**Inline fragment examples** have at most 3 lines of executable code, no `use` statements, and no
type declarations. Fragments may omit the prologue.

```php
Code::OK->value;
```

The criteria are mechanical: a block meeting any self-contained condition gets the prologue. A
block meeting every fragment condition may omit it. There is no middle ground.

The `#` convention for inline comments applies only to code examples inside Markdown files. PHP
files under `src/` and `tests/` have no inline comments at all, except `# TODO: <reason>` (see
rule 16 in `php-library-code-style.md`).

### FAQ

FAQ entries are numbered with zero-padded prefixes and end with a question mark:

```markdown
### 01. Why is DomainEvent close to a marker interface?

A domain event is a fact about something that happened in the domain. The contract carries only
`revision()` so the library can route schema migrations through upcasters.

> Vaughn Vernon, *Implementing Domain-Driven Design* (Addison-Wesley, 2013), Chapter 8,
> "Domain Events".
```

Bibliographic citations follow `> Author, *Title* (Publisher, Year), Chapter X, "Section Name".`
The chapter and section fragments are optional when the title is precise enough. Multiple
citations stack as separate blockquote lines.

### License and Contributing

```markdown
## License

**<LibName>** is licensed under [MIT](LICENSE).
```

```markdown
## Contributing

Please follow the [contributing guidelines](https://github.com/tiny-blocks/.github/blob/main/CONTRIBUTING.md) to
contribute to the project.
```

## Structured data

Tables are preferred to prose for structured values: enum cases, the options of an argument, default
values, and configuration matrices. Methods are never listed in a table, because each one has its own
heading. Column layout is chosen per case. No fixed column set is mandated.

## Required repository files

In addition to the README, every library repository contains the files below. Their canonical
bodies are the drop-in assets in the `tiny-blocks-create` skill, except `LICENSE`, which has no asset.
This rule only asserts they must exist and match those assets.

- `LICENSE`: MIT, with the line `Copyright (c) <current year> Tiny Blocks`. A single year, not a range.
- `SECURITY.md`: security policy (supported versions, private reporting via GitHub Security
  Advisories). `<lib-name>` is substituted.
- `.github/ISSUE_TEMPLATE/bug_report.md`: bug report template (`labels: bug`).
- `.github/ISSUE_TEMPLATE/feature_request.md`: feature request template (`labels: enhancement`).
- `.github/PULL_REQUEST_TEMPLATE.md`: pull request template linking the centralized contributing
  guidelines, with the standard checklist (`make review` passes, `make tests` passes).
- `.github/copilot-instructions.md`: points GitHub Copilot at `.claude/CLAUDE.md` and
  `.claude/rules/` as the source of truth for generated code.
