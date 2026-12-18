# gedcards

Write one small YAML file per person, keep the folder in git, and compile it into
a [GEDCOM 5.5.1](https://gedcom.io/specifications/ged551.pdf) file that genealogy
software imports. You never touch `.ged` syntax: no `@I42@` cross references to keep
straight, no encoding roulette, and a diff that shows a person changing rather than
a line number moving. Built for Slavic names: patronymics and married surnames, which
GEDCOM 5.5.1 has no standard place for, are decided once by the compiler.

- **Cards are the source of truth.** The `.ged` is a derived artifact: never edited by
  hand, safe to delete and rebuild.
- **Slavic names are first-class.** `patronymic` is a separate field, joined into the
  given name on the way out; `married_surname` becomes `_MARNM`, the extension
  MyHeritage reads for a surname taken at marriage.
- **Deterministic.** Byte-for-byte identical output for the same input, so a rebuild
  produces no spurious diff. Golden tests compile the same cards in reverse order and
  assert the bytes match.
- **Every error in one run.** All problems are reported together, so you fix a batch
  instead of one per rebuild — and when anything is wrong, nothing is written.
- **Typos get a suggestion.** An unknown `father: ivanof-pyotr` answers with
  `did you mean ivanov-pyotr?`.
- **Imports an existing tree.** `gedc import` turns a GEDCOM 5.5.1 export into cards,
  so you don't retype anyone.
- **UTF-8 throughout.** Cyrillic goes in and comes out unchanged, with `1 CHAR UTF-8`
  in the header.
- **Small.** One direct dependency (`serde_norway`), 14 crates in a release build.

Two cards in — a son names his father by file name:

```yaml
# people/ivanov-pyotr.yaml
name: Пётр
surname: Иванов
sex: M
```

```yaml
# people/ivanov-ivan.yaml
name: Иван
patronymic: Петрович
surname: Иванов
sex: M
birth:
  date: ~1925
father: ivanov-pyotr
```

`gedc build`, and `family.ged` gets the people, the family the compiler derived, and
every `@…@` reference wired up (header and trailer omitted):

```
0 @I1@ INDI
1 NAME Иван Петрович /Иванов/
2 GIVN Иван Петрович
2 SURN Иванов
1 SEX M
1 BIRT
2 DATE ABT 1925
1 FAMC @F1@
0 @I2@ INDI
1 NAME Пётр /Иванов/
2 GIVN Пётр
2 SURN Иванов
1 SEX M
1 FAMS @F1@
0 @F1@ FAM
1 HUSB @I2@
1 CHIL @I1@
```

> **Status: early.** A card carries a full name, a sex, birth, death, burial and
> religious events, a note, and its relationships; the compiler emits `INDI` and `FAM`
> records — enough for a tree a viewer can draw. Sources, occupations and media are not
> supported yet. The output is written to the 5.5.1 spec, but it has not yet been
> round-tripped through a real genealogy service, so treat import compatibility as
> untested rather than promised.

---

## Contents

- [Getting started](#getting-started)
- [Names](#names)
- [Dates and events](#dates-and-events)
- [Relationships](#relationships)
- [Notes](#notes)
- [Ids](#ids)
- [Importing an existing tree](#importing-an-existing-tree)
- [Errors](#errors)
- [Editor completion](#editor-completion)
- [Library](#library)
- [Development](#development)
- [License](#license)

---

## Getting started

**1. Install Rust** (1.88 or newer), if you don't have it:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
. "$HOME/.cargo/env"
```

**2. Install the `gedc` binary:**

```bash
cargo install --locked --git https://github.com/finnan444/gedcards
```

**3. Make a git repository for your tree:**

```bash
mkdir my-tree
cd my-tree
git init
echo family.ged > .gitignore
```

Already have a `.ged` export? Run [`gedc import`](#importing-an-existing-tree) here
instead of steps 4–5.

**4. Write `tree.yaml`** — it holds what goes into the GEDCOM header:

```yaml
submitter: Иван Иванов
language: Russian
```

Both keys are required, and any other key fails the build. `submitter` is you, the
tree's owner; `language` is a GEDCOM language name such as `Russian` or `English`,
copied into the header's `1 LANG` as written.

**5. Write one card per person in `people/`.** `gedc new` starts one, creating `people/`
if it is not there yet and printing the path it wrote:

```bash
gedc new ivanov-ivan
```

The file name without its extension is that person's [id](#ids), so
`people/ivanov-ivan.yaml` is the person `ivanov-ivan`. The three required fields are
empty, the common optional ones commented out:

```yaml
name:
surname:
sex:
# patronymic:
# married_surname:
# birth:
#   date:
#   place:
# death:
#   date:
#   place:
# father:
# mother:
# marriage:
#   spouse:
#   date:
#   place:
```

Fill in `name`, `surname` and `sex` (`M` or `F`); until you do, a build names each empty
field (`name: required field is missing`). The other fields — `burial`, the
[religious events](#religion-and-religious-events), [`note`](#notes) — are described
below. An existing card is never overwritten.

**6. Build:**

```bash
gedc build
```

This writes `family.ged` next to `tree.yaml`, and prints how many people it wrote.
Your directory now looks like this:

```
my-tree/
  .gitignore
  tree.yaml
  family.ged      <- generated, ignored by git
  people/
    ivanov-ivan.yaml
```

**7. Import `family.ged`** into whatever genealogy service or desktop app you use.
Rebuild and re-import whenever the cards change — the `.ged` is disposable.

---

## Names

`name`, `surname` and `sex` (`M` or `F`) are required. `patronymic` and
`married_surname` are optional:

```yaml
name: Мария
patronymic: Петровна
surname: Сидорова
married_surname: Иванова
sex: F
```

The patronymic is part of the name — it compiles to `1 NAME Мария Петровна /Сидорова/`
with `2 GIVN Мария Петровна` — but it stays its own field on the card rather than being
glued onto `name`. Why, and what the alternatives cost, is in
[ADR 0002](docs/adr/0002-patronymic-joins-the-given-name.md).

`surname` is always the surname at birth. A `married_surname` is emitted as `2 _MARNM`,
the extension MyHeritage uses, which is what makes maiden names display correctly after
import. It is the surname taken at marriage, and a [divorce](#relationships) leaves it
alone: whether the name was kept afterwards is not something the card says either way.

`surname` may be left out when only the married name is known; a card needs at least
one of the two. The married surname is then emitted as the name itself, tagged
`2 TYPE married`, so `gedc import` reads it back as `married_surname`
([ADR 0004](docs/adr/0004-a-married-surname-without-a-birth-one.md)):

```yaml
name: Мария
married_surname: Иванова
sex: F
```

```
1 NAME Мария /Иванова/
2 TYPE married
2 GIVN Мария
2 SURN Иванова
```

---

## Dates and events

`birth`, `death` and `burial` are blocks carrying a `date`, a `place`, or both.
Any of them may also carry `coords` — a pin on the place — a `note`, an `age` and a
`cause`; the last two read most naturally on a death:

```yaml
name: Пётр
surname: Иванов
sex: M
birth:
  date: 1947-03-12
  place: Тверь
death:
  date: 2020-08-28
  place: Москва
  age: 73
  cause: Stroke
burial:
  place: Николо-Архангельское кладбище
  coords: 55.7314, 37.9256
  note: участок 42, у главной аллеи слева
```

- `age` and `cause` become `2 AGE` and `2 CAUS`. An event with only them, no date or
  place, compiles to a bare `Y` line such as `1 DEAT Y`.
- `coords` are `latitude, longitude` in decimal degrees, negative for south or west.
  They compile to `3 MAP` with `4 LATI N55.7314` / `4 LONG E37.9256` under the place,
  so they **need a `place`**; a pin on its own is a compile error.
- `note` is a free line, emitted as `2 NOTE`.

A date is written as an ISO subset, optionally prefixed with an imprecision marker:

| Card | GEDCOM |
|---|---|
| `1995-07-25` | `25 JUL 1995` |
| `1995-07` | `JUL 1995` |
| `1995` | `1995` |
| `~1910` | `ABT 1910` |
| `<1910` | `BEF 1910` |
| `>1910` | `AFT 1910` |

Anything else is a compile error. **Precision the card does not state is never
invented:** a year-only date stays a year, and a place with no date is a perfectly
good event.

> One YAML wrinkle: `>` starts a block scalar, so an after-date has to be quoted —
> `date: '>1910'`. The other five forms are written as they appear above.

### Religion and religious events

`christening`, `baptism`, `confirmation` and `first_communion` are the same event
block as `birth` — a `date`, a `place`, or both, with the same `coords` and `note` —
and compile to the standard GEDCOM events `CHR`, `BAPM`, `CONF` and `FCOM`. A
`religion` names the denomination as a free line, emitted as the individual's `1 RELI`:

```yaml
name: Борис
surname: Орлов
sex: M
birth:
  date: 1899-05-02
christening:
  date: 1899-05-10
  place: Москва
confirmation:
  date: 1913
first_communion:
  date: 1911
religion: Православие
```

**`christening` or `baptism`?** A child baptized soon after birth — the usual case —
is `christening` (`CHR`). Use `baptism` (`BAPM`) for an adult, or when the record does
not give the age. These are the ordinary religious events, not the LDS ordinances
(`BAPL`/`CONL`); the GEDCOM definitions behind the split are in
[the spec notes](docs/research/gedcom-religion-baptism-godparents.md). In the file
`CHR` follows the birth, while `BAPM`, `CONF` and `FCOM` come after the death and burial:
that is the order GEDCOM groups events in.

---

## Relationships

A card names its parents by id, and one card of a married pair carries the `marriage`:

```yaml
name: Иван
surname: Иванов
sex: M
father: ivanov-pyotr
mother: sidorova-maria
marriage:
  spouse: petrova-anna
  date: 1970-09-12
  place: Тверь
```

`FAM` records are never authored: the compiler derives them, one per distinct
(father, mother) pair — see [ADR 0001](docs/adr/0001-no-family-entities.md).
Children naming the same pair land in the same family and get `FAMC`, the parents get
`FAMS`, and a declared marriage becomes `MARR` with whatever date and place it carried.
**Remarriages need no special handling:** another pairing is another pair, and so
another `FAM`. A card carries one `marriage`, so a second marriage goes on the other
spouse's card.

Either parent may be left out — a child with only a known mother yields a family with
one spouse. A `marriage` carrying neither date nor place is still worth writing: it is
what pairs a childless couple.

A marriage that ended carries a `divorce`, written inside it:

```yaml
marriage:
  spouse: petrova-anna
  date: 1970-09-12
  place: Тверь
  divorce:
    date: 1981-04
```

That becomes `1 DIV` right after the `MARR`, with whatever date and place it carried,
both optional. A bare `divorce:` — ended, date unknown — compiles to `1 DIV Y`. It nests
inside the marriage so that with several marriages it is clear which one ended.

Children come out in birth order, the ones with no birth date last.

The marriage goes on exactly one of the two cards; declaring it on both is a compile
error. So is naming an id no card has, a `father` who is not `M`, a `mother` who is not
`F`, or a spouse of the same sex.

---

## Notes

A card carries a top-level `note` for anything about the person themselves that no
other field holds — how they were remembered, a story worth keeping:

```yaml
name: Александра
surname: Волкова
sex: F
note: Любимая бабушка, всегда звали бабушкой Шурой — жили с мамой в коммуналке, вкусно готовила
```

It is one free line, emitted as the individual's `1 NOTE` — unlike an
[event's `note`](#dates-and-events), which belongs to that event.

---

## Ids

An id is the card's file name without the extension, and it is what `father`, `mother`
and `spouse` reference. Use a latin transliteration, surname first — `ivanov-ivan`, and
for namesakes a birth-year suffix, `ivanov-pyotr-1947`. Lowercase latin letters, digits
and single inner hyphens only. The surname at birth leads so that `people/` sorts into
families — the same order `gedc import` derives; a card with only a
[`married_surname`](#names) leads with that. `gedc new` refuses a bad id before writing
anything.

---

## Importing an existing tree

Already have a tree — a MyHeritage export, a file from another tool? `gedc import`
reads a GEDCOM 5.5.1 file and writes `tree.yaml` and one card per person into the
current directory, so you can move it onto this workflow without retyping anyone:

```bash
mkdir my-tree && cd my-tree
gedc import ~/Downloads/my-heritage-export.ged
```

`tree.yaml` needs a submitter — the tree's owner, you — and an export often carries
none. `--submitter` fills it in, or overrides the file's:

```bash
gedc import --submitter "Пётр Рыковский" ~/Downloads/my-heritage-export.ged
```

Each person's id is derived from their name — the surname and the first given name,
transliterated to a latin slug (`Пётр Сергеевич /Иванов/` becomes `ivanov-pyotr`),
with a birth-year suffix for namesakes (`ivanov-pyotr-1947`), or a numeric one where
the year is unknown or shared. The scheme, and why it is not GOST or ICAO, is in
[ADR 0003](docs/adr/0003-import-transliteration-and-id-derivation.md).

> **Import reads back what a card can hold, and names the rest.** If the file has
> anything a card cannot hold, import lists it and writes nothing — otherwise the next
> build would quietly lose it.

**Read into cards:**

- the name — `NAME` with `GIVN`, `SURN`, `_MARNM`, and `TYPE married` for a
  [`married_surname`](#names) — and `SEX`;
- `BIRT`, `DEAT`, `BURI` and the religious events `CHR`, `BAPM`, `CONF`, `FCOM`, with
  their dates, places, coordinates, notes, ages and causes; `RELI`;
- a `NOTE` on the person, as the card's [`note`](#notes);
- `FAM` records: `HUSB` and `WIFE` become each child's `father` and `mother`, and
  `MARR`/`DIV` a `marriage` block on one spouse's card.

**Named as an error, nothing written:** any tag with no card field yet — a name piece
like `NPFX`, a `SOUR` citation, an `OCCU` — a missing submitter, and a header without
`LANG`.

**Dropped silently:** header metadata, `RIN`, and every `_`-prefixed vendor tag other
than `_MARNM` (`_UID`, `_UPD` and the like) — record keys, not facts about a person
([ADR 0003](docs/adr/0003-import-transliteration-and-id-derivation.md)).

A patronymic comes back inside `name`: `GIVN` fuses it into the given name with no way
to split it out reliably ([ADR 0002](docs/adr/0002-patronymic-joins-the-given-name.md)).
Import refuses to run where a `tree.yaml` already exists.

---

## Errors

Every problem in the input is reported in one run, so you fix a batch at a time rather
than one error per rebuild. Because a mistyped id is the usual way a reference goes
wrong, an unknown one names the closest id there is:

```
error: ivanov-ivan: father: no card with id ivanof-pyotr, did you mean ivanov-pyotr?
error: ivanov-pyotr: birth.date: expected a date like 1995-07-25, 1995-07 or 1995, optionally prefixed with ~, < or >
error: ivanov-pyotr: age: unknown key
3 problem(s) found, family.ged not written
```

> **When anything is wrong, nothing is written.** A failed build leaves the previous
> `family.ged` untouched, and exits non-zero.

---

## Editor completion

`gedc schema` prints a [JSON Schema](https://json-schema.org) for the cards of the
current tree, with the ids baked into it — `father` lists the men, `mother` the women,
`marriage.spouse` everybody:

```bash
mkdir -p .vscode
gedc schema > .vscode/people.schema.json
```

Point your editor at it. In VS Code, with the
[YAML extension](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml),
that is `.vscode/settings.json`:

```json
{
  "yaml.schemas": {
    "./.vscode/people.schema.json": "people/*.yaml"
  }
}
```

Typing `father:` now offers the ids there are, and a mistyped one, an unknown key, a
`sex` that is neither `M` nor `F` or a date the compiler would refuse gets a squiggle
where you typed it — rather than at the next build.

> **Regenerate the schema after adding or removing a card.** The ids are baked into it;
> the output is deterministic, so regenerating without a change produces no diff.

---

## Library

The CLI is a thin wrapper over four seams, each taking text and returning text —
no filesystem involved, which is also how the tests drive them:

```rust
use gedcards::{Card, compile};

let config = "submitter: Иван Иванов\nlanguage: Russian\n";
let cards = [Card {
    id: "ivanov-ivan".to_string(),
    yaml: "name: Иван\nsurname: Иванов\nsex: M\n".to_string(),
}];

match compile(config, &cards) {
    Ok(ged) => print!("{ged}"),
    Err(diagnostics) => {
        for diagnostic in diagnostics {
            eprintln!("{diagnostic}");
        }
    }
}
```

`gedcards::schema(&cards)` is the second: the same cards in, the JSON Schema
`gedc schema` prints out. `gedcards::new_card(id)` is the third: an id in, the text of a
new card out — or the diagnostic saying the id is not a slug, the one `compile` would
report once the file existed. Writing it is the caller's business.
`gedcards::import(ged, submitter)` is the fourth: GEDCOM text in, the `tree.yaml` text
and the cards out.

---

## Development

```bash
just          # list recipes
just build    # build the binary
just test     # run the test suite (95 tests)
just lint     # rustfmt, clippy, cargo sort, machete, deny
just check    # lint + test
```

`just install-tools` installs the extra cargo subcommands `just lint` depends on, and
`just install-hooks` installs the lefthook pre-push hook that runs `just check`.

Design decisions that were expensive to make are written down in [docs/adr/](docs/adr/),
and the background reading behind them in [docs/research/](docs/research/).

---

## License

MIT or Apache-2.0, at your option.
