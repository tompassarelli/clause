# Clause authoring card

This card is generated from compiler-owned examples. It is a curated current vocabulary, not an exhaustive language specification. The checked examples and diagnostics from the consuming project's immutable Clause compiler pin are authoritative.

Use that pin's workbench directly:

- `clause-workbench authoring-card` prints this card.
- `clause-workbench check-source FILE.clause` reads, elaborates, lowers, and opens the source in the resident execution workbench.
- `clause-workbench project-nix FILE.clause [OUTPUT]` checks `using Nix` relations and renders their typed flake projection.

Live source tooling offers an explicit checked scalar-effect replacement, not arbitrary text-reload continuity. Use `scalar_effects()` and `edit_scalar_effect()` with the captured generation and exact offered node; settle any pending candidate first. Native and Wasm carry the actual live world internally through the checked operation. Retained explanations describe accepted Steps; finite interventions query an isolated recorded pre-state without applying input or admitting a world. See `docs/live-source-semantics.md` for the compiler/runtime and passive browser contract, bounds, and remaining limits.

## Declared transition sentences

A reading names a sentence whose body supplies the ordinary checked preconditions and atomic changes. Invoke it as the sole body of an on handler. Each pattern binding occurs once and is used in the body; other bindings are local. Role contracts infer capture types and reject wrong types or unbound effects. Change the body once to change every use. This first slice does not nest readings or combine several sentences in one handler.

Catalog ID: `transition-reading`

```clause
F64
Meter

amount
  domain: Meter
  range: F64
  cardinality: one

meter
  amount: 2.0

reading ?item gains ?increment
  when
    ?item amount ?prior
  withdraw
    ?item amount ?prior
  include
    ?item amount ?prior + ?increment

on add ?prior
  ?prior gains 3.0
```

## Typed pure callables and text interpolation

A named callable gives each argument and result its type, and its body returns one value without mutable output state. `export` exposes its checked signature to generated JavaScript and declarations. Text interpolation checks the same named bindings and pure expressions; effects and type mismatches reject. `compile-js SOURCE.clause OUTPUT.js` opens and checks the source before emitting the module and adjacent declarations.

Catalog ID: `pure-callable`

```clause
export missing-leaf(?node: Text, ?edge: Text, ?leaf: Text, ?summary: Text): Text
  "firn: '{?node} {?edge}' requires a leaf node\nUsage: firn {?node} {?edge} {?leaf}\n  {?summary}\n"
```

## Checked Unicode scalar conversion

codepoint(Text) accepts exactly one Unicode scalar and returns its F64 scalar value. from-codepoint(F64) accepts a finite integral scalar from 0 through 0x10ffff excluding surrogates and constructs Text. Invalid scalar arguments reject, without replacement or coercion. Source-owned JSON escape handling and byte-offset arithmetic can compose these operations.

Catalog ID: `unicode-scalars`

```clause
export scalar(?value: Text): F64
  codepoint(?value)

export character(?value: F64): Text
  from-codepoint(?value)

export roundtrip(?value: Text): Text
  from-codepoint(codepoint(?value))
```

## Finite integer ranges and checked indexing

range(end) constructs ordered F64 integers from zero up to the exclusive end. The end must be finite, nonnegative and integral; the portable sequence count limit rejects oversized allocation. at(sequence, index) preserves the exact element contract and rejects invalid or out-of-range indices. Arguments evaluate once in source order. Existing folds express dynamic padding and row-by-row title distance in this complete source.

Catalog ID: `finite-iteration`

```clause
export pad-right(?text: Text, ?width: F64): Text
  ?length: count(characters(?text))
  if(?length >= ?width, ?text,
    fold(range(?width - ?length), ?text, ?padded, ?index, ?padded ++ " "))

minimum(?left: F64, ?right: F64): F64
  if(?left <= ?right, ?left, ?right)

distance-row(?previous: Sequence<F64>, ?letter: Text, ?right: Sequence<Text>): Sequence<F64>
  fold(range(count(?right)), [at(?previous, 0) + 1], ?row, ?column,
    append(?row,
      minimum(minimum(at(?row, ?column) + 1, at(?previous, ?column + 1) + 1),
        at(?previous, ?column) + if(?letter = at(?right, ?column), 0, 1))))

export title-distance(?left: Text, ?right: Text): F64
  ?right-letters: characters(?right)
  ?last-row: fold(characters(?left), range(count(?right-letters) + 1), ?previous, ?letter,
    distance-row(?previous, ?letter, ?right-letters))
  at(?last-row, count(?right-letters))

export similarity(?left: Text, ?right: Text): F64
  ?normalized-left: lowercase(?left)
  ?normalized-right: lowercase(?right)
  ?left-length: count(characters(?normalized-left))
  ?right-length: count(characters(?normalized-right))
  ?longest: if(?left-length >= ?right-length, ?left-length, ?right-length)
  if(?longest = 0, 1, 1 - title-distance(?normalized-left, ?normalized-right) / ?longest)
```

## Strict local denotations

Inside a callable body, `?name: expression` binds one value with its exact inferred type for subsequent lines. Evaluation is strict, once and in source order, including unused bindings. A final expression supplies the result. Duplicate, self-referential and unresolved names reject; procedure effects still require a procedure.

Catalog ID: `local-denotation`

```clause
Window:
  id: F64
  app-id: Text
  title: Text

Mark:
  subject: Text
  window: Window
  marked-at: Text

export mark-window(?marks: Sequence<Mark>, ?letter: Text, ?window: Window, ?timestamp: Text): Sequence<Mark>
  ?subject: "@mark-{lowercase(?letter)}"
  ?mark: {subject: ?subject, window: ?window, marked-at: ?timestamp}
  if(fold(?marks, false, ?found, ?existing, ?found or ?existing.subject = ?subject),
    fold(?marks, [], ?updated, ?existing,
      append(?updated, if(?existing.subject = ?subject, ?mark, ?existing))),
    append(?marks, ?mark))
```

## Typed callable composition

A callable can invoke another checked pure callable in its source scope, including a later definition. Arguments evaluate once before the body; an unused argument may still fail. Conditional branches remain lazy, and private definitions remain private in generated JavaScript.

Catalog ID: `pure-composition`

```clause
export missing-command(?node: Text, ?edge: Text): Text
  if(?edge = "add", missing-leaf(?node, ?edge, "<name>", "Add a module"), "")

missing-leaf(?node: Text, ?edge: Text, ?leaf: Text, ?summary: Text): Text
  "firn: '{?node} {?edge}' requires a leaf node\nUsage: firn {?node} {?edge} {?leaf}\n  {?summary}\n"
```

## Literal multiline Text in callables

A triple-quoted callable value uses the same indentation margin, escape decoding, and final-newline semantics as other multiline Text. Quotes, comment markers, braces, and dollar syntax remain literal content; no callable interpolation occurs inside triple quotes. Write a doubled backslash for a literal backslash.

Catalog ID: `multiline-callable`

```clause
export script(): Text
  """
  echo "ready" # retained
    printf '%s\\n' "${HOME:-}" "{?literal}" "$@"

  case "$1" in *) echo '\\path' ;; esac
  """

export wrapped()
  {script: script()}
```

## Checked alternative outcomes

An explicit alternative contract such as Execution | Diagnostic accepts either exact value shape. match checks each case binding against its declared alternative, requires every alternative exactly once, and evaluates only the selected body. Missing cases, overlapping alternatives, and invalid payload fields reject. Values retain their ordinary record representation in native invocation and JavaScript; no tag or empty filler fields are needed.

Catalog ID: `callable-outcomes`

```clause
Command:
  node: Text
  edge: Text
  summary: Text
  executable: Text

Execution:
  executable: Text
  arguments: Sequence<Text>

Diagnostic:
  message: Text
  status: F64

command(): Command
  {node: "module", edge: "list", summary: "list modules", executable: "firn-inventory"}

dispatch-command(?command: Command, ?args: Sequence<Text>): Execution | Diagnostic
  if(?args = [?command.node, ?command.edge],
    {executable: ?command.executable, arguments: [?command.node, ?command.edge, "all"]},
    {message: "Unknown command\n", status: 1})

export dispatch(?args: Sequence<Text>)
  dispatch-command(command(), ?args)

export describe(?args: Sequence<Text>): Text
  match(dispatch(?args),
    ?request: Execution => "{?request.executable} {join(?request.arguments, " ")}",
    ?error: Diagnostic => "{?error.status}: {?error.message}")
```

## Inferred records and exact foreign construction

A callable may omit its result annotation when its checked body determines one exact type. Nested records infer every field, including delayed foreign values. A private foreign declaration may bind a Record type parameter; each use retains the complete actual record contract, and repeated uses of a parameter must agree. Foreign results, target, member and failure remain explicit. This complete example includes all foreign declarations; it does not assume a shared library or import mechanism.

Catalog ID: `inferred-construction`

```clause
Package:
  foreign: "nixpkgs"
  type: "Package"

Option:
  foreign: "nixpkgs/lib"
  type: "Option"

Definition:
  foreign: "nixpkgs/lib"
  type: "Definition"

foreign btop(): Package
  construction: "nix"
  get: "btop"
  from: "pkgs"
  failure: throw

foreign enabled(): Bool
  construction: "nix"
  get: "myConfig.modules.btop.enable"
  from: "config"
  failure: throw

foreign enable-option(?description: Text): Option
  construction: "nix"
  call: "mkEnableOption"
  from: "lib"
  failure: throw

foreign when-enabled<Body: Record>(?condition: Delayed<nix,Bool>, ?body: Body): Definition
  construction: "nix"
  call: "mkIf"
  from: "lib"
  failure: throw

export btop-module()
  {options: {myConfig: {modules: {btop: {enable: enable-option("Enable btop system monitor")}}}},
   config: when-enabled(enabled(), {environment: {systemPackages: [btop()]}})}
```

## Target equality and lazy conditionals

Equality with a delayed operand checks the exact eventual type and target, then constructs delayed Bool. An if with delayed Bool constructs a target conditional with one exact eventual result type; target evaluation forces only its selected branch. Ordinary values may participate without changing their value, and mixed targets or branch types reject.

Catalog ID: `delayed-predicates`

```clause
foreign polarity(): Text
  construction: "nix"
  get: "polarity"
  from: "config"
  failure: throw

foreign selected(): Text
  construction: "nix"
  get: "selected"
  from: "config"
  failure: throw

foreign unselected(): Text
  construction: "nix"
  get: "unselected"
  from: "config"
  failure: throw

export dark()
  polarity() = "dark"

export mode()
  if(polarity() = "dark", "1", "0")

export lazy()
  if(polarity() = "dark", selected(), unselected())
```

## Typed external root values

A delayed foreign declaration uses bare `get: root` to reference its external root directly, with no arguments or member selection. The declared result remains the eventual value contract. Quoted `get: "root"` selects an ordinary member named root. Nix retains the actual external value and its target interpolation semantics; native and JavaScript execution reject delayed construction.

Catalog ID: `foreign-root`

```clause
foreign location(): Text
  construction: "nix"
  get: root
  from: "flakeRoot"
  failure: throw

foreign named-root(): Text
  construction: "nix"
  get: "root"
  from: "config"
  failure: throw

export root-path()
  "{location()}/settings.ini"

export member-path()
  "{named-root()}/settings.ini"
```

## Ordered arguments and typed foreign procedures

Sequences preserve order and repeated values; named record contracts check each field. Pure dispatch composes a typed message and status. Explicit foreign declarations identify the actual module/member, input/output types and throwing failure contract; procedures permit those accesses. Native invocation without a foreign binding rejects. This executable comparison covers only the existing firn module-add missing-name branch.

Catalog ID: `foreign-cli`

```clause
DispatchError:
  message: Text
  status: F64

missing-leaf(?node: Text, ?edge: Text, ?leaf: Text, ?summary: Text): Text
  "firn: '{?node} {?edge}' requires a leaf node\nUsage: firn {?node} {?edge} {?leaf}\n  {?summary}\n"

foreign arguments(): Sequence<Text>
  get: "argv"
  from: "node:process"
  failure: throw

foreign write-output(?fd: F64, ?message: Text): F64
  call: "writeSync"
  from: "node:fs"
  failure: throw

export dispatch(?args: Sequence<Text>): DispatchError
  require(?args = ["module", "add"],
    {message: missing-leaf("module", "add", "<name>", "scaffold a minimal module (.bnix + .nix)"), status: 1},
    "This comparison covers firn module add without a leaf")

procedure deliver(?outcome: DispatchError): F64
  write-output(2, ?outcome.message)
  ?outcome.status

export procedure run(): F64
  deliver(dispatch(drop(arguments(), 2)))
```

## Typed command arguments and selected Text output

`run-text SOURCE.clause HANDLER SUBJECT ROLE [TEXT ...]` passes each argument as one exact Text value to a checked handler and prints the selected source-owned Text field after admission. Arity, type, execution and projection failures produce no output. Arguments are not split or evaluated as source.

Catalog ID: `command-text`

```clause
Text
Command
Response

node
  domain: Command
  range: Text
  cardinality: one
edge
  domain: Command
  range: Text
  cardinality: one
summary
  domain: Command
  range: Text
  cardinality: one
output
  domain: Response
  range: Text
  cardinality: one

list
  node: "module"
  edge: "list"
  summary: "list modules"
status
  node: "module"
  edge: "status"
  summary: "show module status"
response
  output: "Unknown command\n"

on describe ?response ?node ?edge
  when
    ?response output ?prior
    ?command node ?node
    ?command edge ?edge
    ?command summary ?summary
  withdraw
    ?response output ?prior
  include
    ?response output "firn " ++ ?node ++ " " ++ ?edge ++ ": " ++ ?summary ++ "\n"
```

## Positioned measurement occurrences

Calibrate each active batch's readings once while preserving its occurrence identities and explicit positions. Equal readings remain independent, including newly appended measurements. An invalid numeric result rejects the whole change.

Catalog ID: `ordered-measurements`

```clause
F64
Bool
Measurement
Batch

position
  domain: Measurement
  range: F64
  cardinality: one
reading
  domain: Measurement
  range: F64
  cardinality: one
batch
  domain: Measurement
  range: Batch
  cardinality: one
active
  domain: Batch
  range: Bool
  cardinality: one

samples
  active: true
archive
  active: false

last
  position: 2.0
  reading: 9.0
  batch: samples
first
  position: 0.0
  reading: 4.0
  batch: samples
middle
  position: 1.0
  reading: 4.0
  batch: samples
saved
  position: 0.0
  reading: 16.0
  batch: archive

on calibrate ?batch ?divisor
  when
    ?batch active true
    ?measurement batch ?batch
    ?measurement position ?position
    ?measurement reading ?reading
  withdraw
    ?measurement reading ?reading
  include
    ?measurement reading sqrt(?reading) / ?divisor

on append ?batch ?position ?reading
  when
    ?batch active true
  create
    ?measurement
  include
    ?measurement batch ?batch
    ?measurement position ?position
    ?measurement reading ?reading
```

## Bindings, focus, and structured values

Ordinary conformance premises constrain the same bindings in declarations, laws, and handlers. Shared-edge focus states a common constraint once and keeps the Reading clean; executable direction remains a separate Mode. A role's declared range selects ordinary field edges for values and patterns, with no repeated constructor or field Referents. A four-binding numeric law and typed field replacement share one atomic transition; checked scalar-effect edits retain the live state identities.

Catalog ID: `coherent-declarations`

```clause
F64
Bool
Item

Point:
  x: F64
  y: F64

limited:
  (shape: F64):
    ?amount ?minimum ?maximum ?result
  ?amount:
    limited between ?minimum and ?maximum as: ?result

mode limited given amount minimum maximum yields result: maybe

law below
  if
    ?minimum:
      shape: F64
    ?minimum <= ?maximum
    ?amount < ?minimum
  then
    ?amount:
      limited between ?minimum and ?maximum as: ?minimum
law inside
  if
    ?minimum <= ?amount
    ?amount <= ?maximum
  then
    ?amount:
      limited between ?minimum and ?maximum as: ?amount
law above
  if
    ?minimum <= ?maximum
    ?amount > ?maximum
  then
    ?amount limited between ?minimum and ?maximum as ?maximum
derive below
derive inside
derive above

position
  domain: Item
  range: Point
  cardinality: one
destination
  domain: Item
  range: Point
  cardinality: one
charge
  domain: Item
  range: F64
  cardinality: one

first
  position:
    x: 2.0
    y: 3.0
  destination:
    x: 8.0
    y: 9.0
  charge: 9.0
second
  position:
    x: 4.0
    y: 5.0
  destination:
    x: 0.0
    y: 0.0
  charge: -4.0

on settle ?item
  when
    ?item:
      position:
        x: ?x
        y: ?y
      destination: ?destination
      charge: ?charge
    (shape: F64):
      ?charge ?limited
    (?charge + 3.0) limited between 0.0 and 10.0 as ?limited
  withdraw
    ?item:
      destination: ?destination
      charge: ?charge
  include
    ?item:
      destination:
        x: ?x
        y: ?y
      charge: ?limited
```

## Derived structured totals

A law can bind finite sums and derive one optional structured value shared by its consumers. Aggregate queries read completed prerequisite relations, including positive recursive closure. Source changes recompute totals atomically; cycles through aggregate dependencies reject without publishing partial values.

Catalog ID: `derived-capacity`

```clause
F64
Text
Component
Workshop
Capacity:
  mass: F64
mass
  domain: Component
  range: F64
  cardinality: one
phase
  domain: Workshop
  range: Text
  cardinality: one
capacity
  domain: Workshop
  range: Capacity
  cardinality: maybe
core
  mass: 8.0
drive
  mass: 7.0
workshop
  phase: "Workshop"
law component-capacity
  if
    ?workshop phase ?phase
    sum ?mass where { ?component mass ?mass } as ?total
  then
    ?workshop capacity Capacity { mass: ?total }
derive component-capacity
on inspect ?workshop
  when
    ?workshop phase ?phase
    ?workshop capacity Capacity { mass: ?mass }
  withdraw
    ?workshop phase ?phase
  include
    ?workshop phase ?phase
```

## Reusable optional structured relations

Positive laws may derive a cardinality-maybe value, including a structured value. Queries consume the same current selection, liveness and health definition. Equal proofs share one value; conflicting conclusions reject, and withdrawn premises remove their consequences.

Catalog ID: `optional-derived-formation`

```clause
F64
Bool
Item
Report

Point:
  x: F64
  z: F64

selected:
  ?item shape Item
  ?value shape Bool
  ?item:
    selected: ?value

mode selected given item yields value: one
alive:
  ?item shape Item
  ?value shape Bool
  ?item:
    alive: ?value

mode alive given item yields value: one
health:
  ?item shape Item
  ?value shape F64
  ?item:
    health: ?value

mode health given item yields value: one
offset:
  ?item shape Item
  ?value shape Point
  ?item:
    offset: ?value

mode offset given item yields value: one
formation:
  ?item shape Item
  ?value shape Point
  ?item:
    formation: ?value

mode formation given item yields value: maybe
total:
  ?report shape Report
  ?value shape F64
  ?report:
    total: ?value

mode total given report yields value: one

law selected-living-formation
  if
    ?item selected true
    ?item alive true
    ?item health ?health
    ?health > 0.0
    ?item offset ?offset
  then
    ?item formation ?offset
derive selected-living-formation

first
  member of: Item
second
  member of: Item
report
  member of: Report
first selected true
first alive true
first health 1.0
first
  offset:
    x: 2.0
    z: 3.0
second selected true
second alive true
second health 1.0
second
  offset:
    x: 2.0
    z: 3.0
report total 0.0

on measure ?report
  when
    ?report total ?prior
    sum ?x where { ?item formation Point { x: ?x, z: ?z } } as ?total
  withdraw
    ?report total ?prior
  include
    ?report total ?total

on select ?item ?selected
  when
    ?item selected ?prior
  withdraw
    ?item selected ?prior
  include
    ?item selected ?selected

on vitality ?item ?health
  when
    ?item health ?prior
  withdraw
    ?item health ?prior
  include
    ?item health ?health

on living ?item ?alive
  when
    ?item alive ?prior
  withdraw
    ?item alive ?prior
  include
    ?item alive ?alive
```

## Checked laws inside checked laws

An acyclic scalar law may call another typed scalar law in its premises. Both execution and feedback consume that definition. Nested laws retain their source origins, and bounded expansion rejects recursion or exhaustion rather than guessing a result.

Catalog ID: `nested-readiness`

```clause
F64
Bool
Text
Device

device-readiness:
  ?enabled shape Bool
  ?charge shape F64
  ?message shape Text
  device enabled ?enabled charge ?charge reports ?message

mode device-readiness given enabled charge yields message: maybe
law device-readiness
  if
    ?enabled enabled with charge ?charge reports ?result
  then
    device enabled ?enabled charge ?charge reports ?result
derive device-readiness

readiness:
  ?enabled shape Bool
  ?charge shape F64
  ?message shape Text
  ?enabled enabled with charge ?charge reports ?message

mode readiness given enabled charge yields message: maybe
enabled:
  ?device shape Device
  ?value shape Bool
  ?device:
    enabled: ?value

mode enabled given device yields value: one
charge:
  ?device shape Device
  ?value shape F64
  ?device:
    charge: ?value

mode charge given device yields value: one
message:
  ?device shape Device
  ?value shape Text
  ?device:
    message: ?value

mode message given device yields value: one

law disabled
  if
    ?enabled = false
  then
    ?enabled enabled with charge ?charge reports "Disabled"
law empty
  if
    ?enabled = true
    ?charge <= 0.0
  then
    ?enabled enabled with charge ?charge reports "Empty"
law ready
  if
    ?enabled = true
    ?charge > 0.0
  then
    ?enabled enabled with charge ?charge reports "Ready"
derive disabled
derive empty
derive ready

device
  member of: Device
device enabled true
device charge 1.0
device message "Unchecked"

on inspect ?device
  when
    ?device enabled ?enabled
    ?device charge ?charge
    ?device message ?prior
    device enabled ?enabled charge ?charge reports ?message
  withdraw
    ?device message ?prior
  include
    ?device message ?message

on use ?device
  when
    ?device enabled ?enabled
    ?device charge ?charge
    device enabled ?enabled charge ?charge reports ?message
    ?message = "Ready"
  withdraw
    ?device charge ?charge
  include
    ?device charge ?charge - 1.0
```

## Composable text search

contains-text(text, query) tests exact substring membership, including an empty query. lowercase(text) applies Unicode lowercase mapping, not locale-specific collation or Unicode normalization. Compose them explicitly for case-insensitive search; both inputs remain typed Text.

Catalog ID: `text-search`

```clause
Text
Bool
Document

text:
  ?document shape Document
  ?text shape Text
  ?document:
    text: ?text

mode text given document yields text: one
matches:
  ?document shape Document
  ?matches shape Bool
  ?document:
    matches: ?matches

mode matches given document yields matches: one

document
  member of: Document
document text ""
document matches false

on search ?document ?text ?query
  when
    ?document text ?prior
    ?document matches ?matched
  withdraw
    ?document text ?prior
    ?document matches ?matched
  include
    ?document text lowercase(?text)
    ?document matches contains-text(lowercase(?text), lowercase(?query))
```

## Exact text-valued conditions

A focused relation condition matches a Text literal using the same typed row equality as numbers and Booleans. Quoting, Unicode, and escaping have their ordinary Text meaning, including for runtime-created subjects.

Catalog ID: `text-selectors`

```clause
Text
Bool
Item

status:
  ?item shape Item
  ?status shape Text
  ?item:
    status: ?status

mode status given item yields status: one

selected:
  ?item shape Item
  ?selected shape Bool
  ?item:
    selected: ?selected

mode selected given item yields selected: one

first
  member of: Item
second
  member of: Item

first status "waiting {世界} \"yes\""
first selected false
second status "finished"
second selected false

on select ?item
  when
    ?item status "waiting {世界} \"yes\""
    ?item selected ?prior
  withdraw
    ?item selected ?prior
  include
    ?item selected true

on spawn ?item
  when
    ?item status "finished"
  create
    ?new
      member of: Item
  include
    ?new status "waiting {世界} \"yes\""
    ?new selected false
```

## Ordinary role contracts

Domain, range, and cardinality facts constrain a binary role. Actual properties establish structural participation without a membership registry. Required properties remain checked across atomic changes.

Catalog ID: `role-contracts`

```clause
Device
F64

charge
  domain: Device
  range: F64
  cardinality: one

lamp
  charge: 2.0

on consume ?device
  when
    ?device charge ?prior
  withdraw
    ?device charge ?prior
  include
    ?device charge ?prior - 1.0
```

## Recursive dependencies with withdrawal

Positive laws derive blockers through prerequisites. Independent support preserves a conclusion; removing the last root removes its consequences, even through cycles. Bounded closure either completes or returns an error without admitting a prefix.

Catalog ID: `recursive-dependencies`

```clause
Task
Root
F64
Text

duration
  domain: Task
  range: F64
  cardinality: one
reason
  domain: Root
  range: Text
  cardinality: one

prerequisite
  domain: Task
  range: Task
  cardinality: many
obstruction
  domain: Task
  range: Root
  cardinality: many
blocker
  domain: Task
  range: Root
  cardinality: many

approval
  reason: "Review approval is missing"
material
  reason: "Build material is unavailable"

build
  duration: 3.0
  prerequisite: design
review
  duration: 1.0
  prerequisite: build
design
  duration: 2.0
  prerequisite: review
  obstruction: approval
  obstruction: material

law direct-obstruction
  if
    ?task obstruction ?root
  then
    ?task blocker ?root
derive direct-obstruction

law prerequisite-obstruction
  if
    ?task:
      prerequisite: ?prior
    ?prior:
      blocker: ?root
  then
    ?task:
      blocker: ?root
derive prerequisite-obstruction

on inspect ?task
  when
    ?task obstruction ?root
  include
    ?task obstruction ?root

on resolve ?task ?root
  when
    ?task obstruction ?root
  withdraw
    ?task obstruction ?root

on obstruct ?task ?root
  when
    ?task prerequisite ?prior
  include
    ?task obstruction ?root
```

## Typed Unicode text operations

trim(text), first-word(text), remaining-words(text), and starts-with(text, prefix) parse bounded UTF-8 text inside checked source. Word boundaries use Unicode whitespace; the remainder preserves internal and trailing whitespace. Empty text yields empty words. Prefix comparison is exact and case-sensitive.

Catalog ID: `text-operations`

```clause
Text
Bool
Document

cleaned:
  ?document shape Document
  ?cleaned shape Text
  ?document:
    cleaned: ?cleaned

mode cleaned given document yields cleaned: one

first-word:
  ?document shape Document
  ?first-word shape Text
  ?document:
    first word: ?first-word

mode first-word given document yields first-word: one

remaining-words:
  ?document shape Document
  ?remaining-words shape Text
  ?document:
    remaining words: ?remaining-words

mode remaining-words given document yields remaining-words: one

prefixed:
  ?document shape Document
  ?prefixed shape Bool
  ?document:
    prefixed: ?prefixed

mode prefixed given document yields prefixed: one

document-main prefixed false
document-main cleaned ""
document-main first word ""
document-main remaining words ""

on tokenize ?document ?input
  when
    ?document cleaned ?cleaned
    ?document first word ?first
    ?document remaining words ?remaining
    ?document prefixed ?prefixed
  withdraw
    ?document cleaned ?cleaned
    ?document first word ?first
    ?document remaining words ?remaining
    ?document prefixed ?prefixed
  include
    ?document cleaned trim(?input)
    ?document first word first-word(?input)
    ?document remaining words remaining-words(?input)
    ?document prefixed starts-with(trim(?input), "/")
```

## Exact text fields and checked integer prefixes

characters(text) exposes Unicode scalar values as Sequence<Text>. split-text(text, delimiter) splits literal occurrences and preserves all empty fields; an empty delimiter selects characters. parse-integer-prefix(text) skips leading ECMAScript whitespace and reads an optional sign and decimal digit prefix, returning a finite F64 or the original rejected Text. Match before arithmetic. Ordinary sequence folds express terminal-field removal, path selection, and CR/LF-only trimming.

Catalog ID: `text-decomposition`

```clause
export letters(?text: Text): Sequence<Text>
  characters(?text)

export parts(?text: Text, ?delimiter: Text): Sequence<Text>
  split-text(?text, ?delimiter)

export integer(?text: Text): F64 | Text
  parse-integer-prefix(?text)

export positive(?text: Text): Bool
  match(parse-integer-prefix(?text),
    ?number: F64 => ?number > 0,
    ?invalid: Text => false)

First:
  found: Bool
  text: Text

first-result(?values: Sequence<Text>): First
  fold(?values, {found: false, text: ""}, ?result, ?value,
    if(?result.found, ?result, {found: true, text: ?value}))

first(?values: Sequence<Text>): Text
  first-result(?values).text

export short-host(?host: Text): Text
  first(split-text(?host, "."))

export layout-main(?checkout: Text): Text
  if(contains-text(?checkout, "/worktrees/"),
    first(split-text(?checkout, "/worktrees/")) ++ "/main",
    if(contains-text(?checkout, "/pins/"),
      first(split-text(?checkout, "/pins/")) ++ "/main", ""))

Take:
  index: F64
  values: Sequence<Text>

take-result(?values: Sequence<Text>, ?count: F64): Take
  fold(?values, {index: 0, values: []}, ?result, ?value,
    {index: ?result.index + 1,
     values: if(?result.index < ?count, append(?result.values, ?value), ?result.values)})

take(?values: Sequence<Text>, ?count: F64): Sequence<Text>
  take-result(?values, ?count).values

last(?values: Sequence<Text>): Text
  fold(?values, "", ?previous, ?value, ?value)

split-fields(?parts: Sequence<Text>): Sequence<Text>
  if(last(?parts) = "", take(?parts, count(?parts) - 1), ?parts)

export delimited(?text: Text, ?delimiter: Text): Sequence<Text>
  if(?text = "", [], split-fields(split-text(?text, ?delimiter)))

export command-argv(?text: Text): Sequence<Text>
  if(?text = "", [], delimited(?text, last(characters(?text))))

export common-main(?directory: Text): Text
  strip-common(split-text(?directory, "/.git"))

strip-common(?parts: Sequence<Text>): Text
  if(last(?parts) = "" and count(?parts) > 1,
    join(take(?parts, count(?parts) - 1), "/.git"), "")

contains(?values: Sequence<Text>, ?candidate: Text): Bool
  fold(?values, false, ?found, ?value, ?found or ?value = ?candidate)

unique(?values: Sequence<Text>, ?candidate: Text): Sequence<Text>
  if(contains(?values, ?candidate), ?values, append(?values, ?candidate))

candidates(?layout: Text, ?common: Text, ?checkout: Text): Sequence<Text>
  unique(if(?common = "", if(?layout = "", [], [?layout]),
    unique(if(?layout = "", [], [?layout]), ?common)), ?checkout)

export main-candidates(?checkout: Text, ?common: Text): Sequence<Text>
  candidates(layout-main(?checkout), common-main(?common), ?checkout)

Line:
  kept: Text
  ending: Text

trimmed-line(?text: Text): Line
  fold(characters(?text), {kept: "", ending: ""}, ?line, ?character,
    if(?character = "\r" or ?character = "\n",
      {kept: ?line.kept, ending: ?line.ending ++ ?character},
      {kept: ?line.kept ++ ?line.ending ++ ?character, ending: ""}))

export trim-line-ending(?text: Text): Text
  trimmed-line(?text).kept

export lease-valid(?text: Text): Bool
  lease-fields-valid(delimited(?text, "\n"))

lease-fields-valid(?fields: Sequence<Text>): Bool
  count(?fields) = 3 and positive(first(?fields)) and positive(first(drop(?fields, 1))) and last(?fields) != ""

all-zero(?text: Text): Bool
  ?text != "" and fold(characters(?text), true, ?zero, ?character, ?zero and ?character = "0")

update-fields-main(?fields: Sequence<Text>): Bool
  count(?fields) = 3 and last(?fields) = "refs/heads/main" and first(?fields) != first(drop(?fields, 1)) and all-zero(first(drop(?fields, 1))) = false

export main-update(?text: Text): Bool
  update-fields-main(delimited(?text, " "))
```

## Reusable checked laws inside finite queries

Query-local scalar laws compose with typed rows, explicit inputs and predicates. Each matching row contributes once even when equal-result law cases overlap. A missing law result excludes that row; an invalid expression or exhausted search remains an error.

Catalog ID: `query-laws`

```clause
F64
Item
Report

magnitude:
  (shape: F64):
    ?input ?output
  magnitude of ?input as ?output

mode magnitude given input yields output: maybe
law negative
  if
    ?value < 0.0
  then
    magnitude of ?value as 0.0 - ?value
law positive
  if
    ?value >= 0.0
  then
    magnitude of ?value as ?value
derive negative
derive positive

amount:
  ?item shape Item
  ?amount shape F64
  ?item:
    amount: ?amount

mode amount given item yields amount: one
total:
  ?report shape Report
  ?total shape F64
  ?report:
    total: ?total

mode total given report yields total: one

first
  member of: Item
second
  member of: Item
report
  member of: Report
first amount -3.0
second amount 4.0
report total 0.0

on measure ?report
  when
    ?report total ?prior
    sum ?magnitude where { ?item amount ?value; magnitude of ?value as ?magnitude } as ?sum
  withdraw
    ?report total ?prior
  include
    ?report total ?sum
```

## Typed lazy value choice

if(condition, yes, no) requires Bool and two values of the expected type. Only the selected branch executes; both branches are checked. It composes with source laws, query contributions, structured fields and atomic updates.

Catalog ID: `scalar-conditional`

```clause
F64
Meter

reading:
  ?meter shape Meter
  ?reading shape F64
  ?meter:
    reading: ?reading

mode reading given meter yields reading: one

meter
  member of: Meter
meter reading 0.0

on measure ?meter
  when
    ?meter reading ?value
  withdraw
    ?meter reading ?value
  include
    ?meter reading if(?value > 0.0, 10.0 / ?value, 0.0)

on inspect ?meter
  when
    ?meter reading ?value
  withdraw
    ?meter reading ?value
  include
    ?meter reading ?value
```

## Explicit finite-query inputs

A query's given list passes exact typed values from the enclosing rule. All other query variables remain local. Count matching optional rows to distinguish presence from absence, including runtime-created referents and withdrawal; exhaustion still fails explicitly.

Catalog ID: `query-inputs`

```clause
F64
Bool
Device

charge:
  ?device shape Device
  ?charge shape F64
  ?device:
    charge: ?charge

mode charge given device yields charge: maybe
available:
  ?device shape Device
  ?available shape Bool
  ?device:
    available: ?available

mode available given device yields available: one

first
  member of: Device
second
  member of: Device
first charge 2.0
first available false
second available false

on inspect ?device
  when
    ?device available ?prior
    sum 1.0 given ?device where { ?device charge ?charge; ?charge > 0.0 } as ?count
  withdraw
    ?device available ?prior
  include
    ?device available (?count > 0.0)

on deplete ?device
  when
    ?device charge ?charge
  withdraw
    ?device charge ?charge

on spawn ?device
  when
    ?device charge ?charge
  create
    ?new
      member of: Device
  include
    ?new charge ?charge
    ?new available false
```

## Checked scalar equality

Equality expressions compare matching Boolean, numeric or Text values and produce Bool. Toggle uses the current admitted pre-state, including runtime-created rows; mixed scalar types are rejected.

Catalog ID: `scalar-equality`

```clause
Bool
Item

selected:
  ?item shape Item
  ?selected shape Bool
  ?item:
    selected: ?selected

mode selected given item yields selected: one

first
  member of: Item
first selected false

on toggle ?item
  when
    ?item selected ?prior
  withdraw
    ?item selected ?prior
  include
    ?item selected (?prior = false)
```

## Boolean results from scalar comparisons

Ordered F64 comparisons >, >=, < and <= produce Bool values. Numeric arithmetic binds more tightly; all assigned values read the same pre-transition state, so a numeric update and its completion flag can be one atomic rule.

Catalog ID: `scalar-comparison`

```clause
F64
Bool
Meter

reading:
  ?meter shape Meter
  ?reading shape F64
  ?meter:
    reading: ?reading

mode reading given meter yields reading: one
positive:
  ?meter shape Meter
  ?positive shape Bool
  ?meter:
    positive: ?positive

mode positive given meter yields positive: one

meter
  member of: Meter
meter reading 25.0
meter positive false

on measure ?meter
  when
    ?meter reading ?value
    ?meter positive ?prior
  withdraw
    ?meter reading ?value
    ?meter positive ?prior
  include
    ?meter reading 0.0
    ?meter positive (?value > 0.0)
```

## Atomic structured value copies

Copy a whole typed record between relations while changing other state in the same rule. All fields read one pre-transition state; runtime-created rows use the same rule and incompatible record types are rejected.

Catalog ID: `structured-value-copy`

```clause
F64
Bool
Item

Point:
  x: F64
  y: F64

position:
  ?item shape Item
  ?position shape Point
  ?item:
    position: ?position

mode position given item yields position: one
destination:
  ?item shape Item
  ?destination shape Point
  ?item:
    destination: ?destination

mode destination given item yields destination: one
moving:
  ?item shape Item
  ?moving shape Bool
  ?item:
    moving: ?moving

mode moving given item yields moving: one

item
  member of: Item
item
  position:
    x: 2.0
    y: 3.0
item
  destination:
    x: 8.0
    y: 9.0
item moving true

on stop ?item
  when
    ?item position ?position
    ?item destination ?destination
    ?item moving ?prior
  withdraw
    ?item destination ?destination
    ?item moving ?prior
  include
    ?item destination ?position
    ?item moving false
```

## Checked scalar square root

sqrt(expression) computes the finite F64 square root, including zero. It composes with arithmetic and source-law bindings; nonnumeric values are rejected, and negative inputs fail without admitting a changed world.

Catalog ID: `scalar-square-root`

```clause
F64
Meter

reading:
  ?meter shape Meter
  ?reading shape F64
  ?meter:
    reading: ?reading

mode reading given meter yields reading: one

meter
  member of: Meter
meter reading 25.0

on measure ?meter
  when
    ?meter reading ?value
  withdraw
    ?meter reading ?value
  include
    ?meter reading sqrt(?value)

on inspect ?meter
  when
    ?meter reading ?value
  withdraw
    ?meter reading ?value
  include
    ?meter reading ?value
```

## Closed finite query sums

Sums F64 contributions over exact finite row matches in the same pre-state. Query-local variables do not capture the enclosing handler; an empty query yields zero, distinct equal-valued referents contribute independently, and exhausted search is an error.

Catalog ID: `finite-sums`

```clause
F64
Bool
Item
Report

enabled:
  ?item shape Item
  ?enabled shape Bool
  ?item:
    enabled: ?enabled

mode enabled given item yields enabled: one
amount:
  ?item shape Item
  ?amount shape F64
  ?item:
    amount: ?amount

mode amount given item yields amount: one
total:
  ?report shape Report
  ?total shape F64
  ?report:
    total: ?total

mode total given report yields total: one
count:
  ?report shape Report
  ?count shape F64
  ?report:
    count: ?count

mode count given report yields count: one

first
  member of: Item
second
  member of: Item
report
  member of: Report
first enabled true
first amount -2.0
second enabled false
second amount 2.0
report total 0.0
report count 0.0

on measure ?report
  when
    ?report total ?prior-total
    ?report count ?prior-count
    sum 1.0 where { ?item enabled true; ?item amount ?value } as ?count
    sum ?value where { ?item enabled true; ?item amount ?value } as ?total
  withdraw
    ?report total ?prior-total
    ?report count ?prior-count
  include
    ?report total ?total
    ?report count ?count

on enable-all ?item
  when
    ?item enabled ?prior
  withdraw
    ?item enabled ?prior
  include
    ?item enabled true

on clear ?item
  when
    ?item enabled ?prior
  withdraw
    ?item enabled ?prior
  include
    ?item enabled false

on create-item ?report ?amount
  when
    ?report total ?prior
  create
    ?item
      member of: Item
  include
    ?item amount ?amount
    ?item enabled true
```

## Explicit semantic applications

Applies one Shape and two scalar roles to a subject without confusing those applications with denotation or representation.

Catalog ID: `explicit-semantic-applications`

```clause
Flake

north
  shape: Flake
  priority: 5
  greeting: "hello"
```

## Scalar state transition

Declares referents and a cardinality-one relation, then replaces one numeric state value atomically.

Catalog ID: `scalar-state-transition`

```clause
F64
Account

balance:
  ?account shape Account
  ?balance shape F64
  ?account:
    balance: ?balance

mode balance given account yields balance: one

operating-account balance 100.0

on deposit ?account
  when
    ?account balance ?balance
  withdraw
    ?account balance ?balance
  include
    ?account balance ?balance + 25.0
```

## Structured keyboard transition

Declares structured and Boolean state, binds a physical key, and updates a Vec3 with scalar arithmetic.

Catalog ID: `structured-keyboard-transition`

```clause
F64
Bool
Player

Vec3:
  x: F64
  y: F64
  z: F64

velocity:
  ?player shape Player
  ?velocity shape Vec3
  ?player:
    velocity: ?velocity

mode velocity given player yields velocity: one

empowered:
  ?player shape Player
  ?empowered shape Bool
  ?player:
    empowered: ?empowered

mode empowered given player yields empowered: one

player-1
  member of: Player
player-1
  velocity:
    x: 0.0
    y: 0.0
    z: 0.0
player-1 empowered true

bind keyboard KeyQ down to planar-burst

on planar-burst ?player
  when
    ?player
      velocity:
        x: ?velocity-x
        y: ?velocity-y
        z: ?velocity-z
    ?player empowered ?was-empowered
    ?was-empowered = true
  withdraw
    ?player
      velocity:
        x: ?velocity-x
        y: ?velocity-y
        z: ?velocity-z
  include
    ?player
      velocity:
        x: ?velocity-x + 3.0
        y: ?velocity-y
        z: ?velocity-z - 2.0
```

## Scalar input transition

Binds one named physical scalar channel to a typed one-argument handler and records its finite observed value.

Catalog ID: `scalar-input-transition`

```clause
F64
Player

camera-heading:
  ?player shape Player
  ?camera-heading shape F64
  ?player:
    camera heading: ?camera-heading

mode camera-heading given player yields camera-heading: one

player-1
  member of: Player
player-1 camera heading 0.0

bind scalar-input CameraHeading to observe-camera-heading

on observe-camera-heading ?player ?heading
  when
    ?player camera heading ?prior
  withdraw
    ?player camera heading ?prior
  include
    ?player camera heading ?heading
```

## Many-valued relation

Retains idempotent values in a cardinality-many relation and requires membership before selecting one.

Catalog ID: `many-valued-relation`

```clause
Root
Item

active:
  ?root shape Root
  ?active shape Item
  ?root:
    active: ?active

mode active given root yields active: one

known:
  ?root shape Root
  ?known shape Item
  ?root:
    known: ?known

mode known given root yields known: many

root active none

on discover ?root ?item
  when
    ?root active ?active
  withdraw
    ?root active ?active
  include
    ?root active ?active
    ?root known ?item

on select ?root ?item
  when
    ?root active ?active
    ?root known ?item
  withdraw
    ?root active ?active
  include
    ?root active ?item
```

## Typed occurrence input

Transports an exact projected Item referent to one reusable selection rule; two items of the same class remain distinct and only selected items advance on tick. Retain the projection's generation with the input.

Catalog ID: `referent-input-transition`

```clause
F64
Bool
Item
ItemClass

item-class:
  ?item shape Item
  ?item-class shape ItemClass
  ?item:
    item class: ?item-class

mode item-class given item yields item-class: one

selected:
  ?item shape Item
  ?selected shape Bool
  ?item:
    selected: ?selected

mode selected given item yields selected: one

progress:
  ?item shape Item
  ?progress shape F64
  ?item:
    progress: ?progress

mode progress given item yields progress: one

first
  member of: Item
second
  member of: Item
shared-class
  member of: ItemClass
first item class shared-class
second item class shared-class
first selected false
second selected false
first progress 0.0
second progress 0.0

bind referent-input Pick as Item to select-item

on select-item ?item ?target
  when
    ?item selected ?prior
    ?item = ?target
  withdraw
    ?item selected ?prior
  include
    ?item selected true

on tick ?item ?dt
  when
    ?item selected true
    ?item progress ?prior
  withdraw
    ?item progress ?prior
  include
    ?item progress ?prior + ?dt
```

## Independent target selection and explicit contributions

Stores a typed Account input on an independent controller, then sums explicitly declared numeric contributions from eligible occurrences against the same pre-step state. Ordinary overlapping replacements reject atomically; accumulate does not imply source-order execution.

Catalog ID: `selected-account-contributions`

```clause
F64
Bool
Controller
Contributor
Account

chosen-account:
  ?controller shape Controller
  ?chosen-account shape Account
  ?controller:
    chosen account: ?chosen-account

mode chosen-account given controller yields chosen-account: one
balance:
  ?account shape Account
  ?balance shape F64
  ?account:
    balance: ?balance

mode balance given account yields balance: one
enabled:
  ?account shape Account
  ?enabled shape Bool
  ?account:
    enabled: ?enabled

mode enabled given account yields enabled: one
selected:
  ?contributor shape Contributor
  ?selected shape Bool
  ?contributor:
    selected: ?selected

mode selected given contributor yields selected: one
contribution:
  ?contributor shape Contributor
  ?contribution shape F64
  ?contributor:
    contribution: ?contribution

mode contribution given contributor yields contribution: one
cooldown:
  ?contributor shape Contributor
  ?cooldown shape F64
  ?contributor:
    cooldown: ?cooldown

mode cooldown given contributor yields cooldown: one

controller
  member of: Controller
first
  member of: Account
  member of: Contributor
second
  member of: Account
alpha
  member of: Contributor
beta
  member of: Contributor

controller chosen account first
first balance 100.0
first enabled true
second balance 200.0
second enabled true
first selected false
first contribution 50.0
first cooldown 0.0
alpha selected true
alpha contribution 7.0
alpha cooldown 0.0
beta selected true
beta contribution 11.0
beta cooldown 0.0

bind referent-input Choose as Account to choose-account
bind referent-input Select as Contributor to select-contributor
bind keyboard Apply down to contribute

on choose-account ?controller ?picked
  when
    ?controller chosen account ?prior
    ?picked balance ?balance
  withdraw
    ?controller chosen account ?prior
  include
    ?controller chosen account ?picked

on select-contributor ?contributor ?picked
  when
    ?contributor selected ?prior
    ?contributor = ?picked
  withdraw
    ?contributor selected ?prior
  include
    ?contributor selected true

on contribute ?contributor
  when
    ?contributor selected true
    ?contributor contribution ?amount
    ?contributor cooldown ?cooldown
    ?cooldown <= 0.0
    controller chosen account ?account
    ?account balance ?balance
    ?account enabled true
  withdraw
    ?contributor cooldown ?cooldown
  include
    ?contributor cooldown 1.0
  accumulate
    ?account balance ?amount

on tick ?contributor ?dt
  when
    ?contributor cooldown ?cooldown
    ?cooldown > 0.0
  withdraw
    ?contributor cooldown ?cooldown
  include
    ?contributor cooldown ?cooldown - ?dt
```

## Text state transition

Accepts bounded UTF-8 text as handler input, stores it in optional state, and replaces it atomically.

Catalog ID: `text-state-transition`

```clause
North
GoalState
Text

goal-state:
  ?north shape North
  ?goal-state shape GoalState
  ?north:
    goal state: ?goal-state

mode goal-state given north yields goal-state: one

goal-title:
  ?north shape North
  ?goal-title shape Text
  ?north:
    goal title: ?goal-title

mode goal-title given north yields goal-title: maybe

goal-objective:
  ?north shape North
  ?goal-objective shape Text
  ?north:
    goal objective: ?goal-objective

mode goal-objective given north yields goal-objective: maybe

goal-tags:
  ?north shape North
  ?goal-tags shape Text
  ?north:
    goal tags: ?goal-tags

mode goal-tags given north yields goal-tags: many

banner:
  ?north shape North
  ?banner shape Text
  ?north:
    banner: ?banner

mode banner given north yields banner: one

north-main
  member of: North
north-main goal state no-goal
north-main banner "North says:\n\"ready\" 🚀"

on create-goal ?north ?title ?objective
  when
    ?north goal state ?state
    ?state = no-goal
    ?objective = "North handles goals elegantly 🚀"
  withdraw
    ?north goal state ?state
  include
    ?north goal state active
    ?north goal title ?title
    ?north goal objective ?objective
    ?north goal tags ?title

on tag-goal ?north ?tag
  when
    ?north goal state ?state
    ?state = active
  withdraw
    ?north goal state ?state
  include
    ?north goal state ?state
    ?north goal tags ?tag

on redirect-goal ?north ?objective
  when
    ?north goal state ?state
    ?state = active
    ?north goal objective ?previous
  withdraw
    ?north goal state ?state
    ?north goal objective ?previous
  include
    ?north goal state ?state
    ?north goal objective "North " ++ ?objective
```

## Multiline Text output

Projects an indented multiline Text value while preserving the document's own quotes, layout, and final newline.

Catalog ID: `multiline-text-output`

```clause
Document
Text

output:
  ?document shape Document
  ?output shape Text
  ?document:
    output: ?output

mode output given document yields output: one

document-main output """
  initial
  """

on render ?document
  when
    ?document output ?previous
  withdraw
    ?document output ?previous
  include
    ?document output """
      {
        title = "North";
        outputs = { nixpkgs, ... }: "Clause emits readable text";
      }
      """
```

## Runtime-created Referent and keyed rows

Creates one typed Referent inside a handler, uses it as the key for several relational rows, and retains immutable Text history on redirect.

Catalog ID: `dynamic-relational-rows`

```clause
North
Goal
GoalStatus
Text

known-goal:
  ?north shape North
  ?known-goal shape Goal
  ?north:
    known goal: ?known-goal

mode known-goal given north yields known-goal: many

goal-title:
  ?goal shape Goal
  ?goal-title shape Text
  ?goal:
    title: ?goal-title

mode goal-title given goal yields goal-title: maybe

goal-objective:
  ?goal shape Goal
  ?goal-objective shape Text
  ?goal:
    objective: ?goal-objective

mode goal-objective given goal yields goal-objective: maybe

goal-status:
  ?goal shape Goal
  ?goal-status shape GoalStatus
  ?goal:
    status: ?goal-status

mode goal-status given goal yields goal-status: maybe

prior-goal-objective:
  ?goal shape Goal
  ?prior-goal-objective shape Text
  ?goal:
    prior objective: ?prior-goal-objective

mode prior-goal-objective given goal yields prior-goal-objective: many

goal-catalog-state:
  ?north shape North
  ?goal-catalog-state shape GoalStatus
  ?north:
    goal catalog state: ?goal-catalog-state

mode goal-catalog-state given north yields goal-catalog-state: one

north-main
  member of: North
ready
  member of: GoalStatus
active
  member of: GoalStatus
north-main goal catalog state ready

on create-goal ?north ?title ?objective
  when
    ?north goal catalog state ?catalog
  create
    ?goal
      member of: Goal
  withdraw
    ?north goal catalog state ?catalog
  include
    ?north goal catalog state ?catalog
    ?north known goal ?goal
    ?goal title ?title
    ?goal objective ?objective
    ?goal status active

on redirect-goal ?north ?goal ?objective
  when
    ?north known goal ?goal
    ?goal objective ?previous
    ?goal status ?status
    ?status = active
  withdraw
    ?goal objective ?previous
  include
    ?goal prior objective ?previous
    ?goal objective ?objective
```

## Finite created relations and per-occurrence contributions

Joins actual runtime-created Goal rows, updates each matching timer, and accumulates each distinct occurrence against one pre-step account balance. Equal-valued creations remain distinct; exact withdrawal removes only its own row. Finite resource exhaustion is an error, never absence. See docs/created-collections.md for bounds and remaining limits.

Catalog ID: `created-timed-contributions`

```clause
F64
Account
Goal

balance:
  ?account shape Account
  ?balance shape F64
  ?account:
    balance: ?balance

mode balance given account yields balance: one
known-goal:
  ?account shape Account
  ?known-goal shape Goal
  ?account:
    known goal: ?known-goal

mode known-goal given account yields known-goal: many
contribution:
  ?goal shape Goal
  ?contribution shape F64
  ?goal:
    contribution: ?contribution

mode contribution given goal yields contribution: one
remaining:
  ?goal shape Goal
  ?remaining shape F64
  ?goal:
    remaining: ?remaining

mode remaining given goal yields remaining: one

account
  member of: Account
account balance 100.0

on create-goal ?account ?amount ?duration
  when
    ?account balance ?balance
  create
    ?goal
      member of: Goal
  include
    ?account known goal ?goal
    ?goal contribution ?amount
    ?goal remaining ?duration

on tick ?account ?dt
  when
    ?account known goal ?goal
    ?goal contribution ?amount
    ?goal remaining ?remaining
    ?remaining > 0.0
  withdraw
    ?goal remaining ?remaining
  include
    ?goal remaining ?remaining - ?dt
  accumulate
    ?account balance ?amount * ?dt

on expire ?account
  when
    ?account known goal ?goal
    ?goal remaining ?remaining
    ?remaining <= 0.0
  withdraw
    ?account known goal ?goal
    ?goal remaining ?remaining

on cancel-goal ?account ?goal
  when
    ?account known goal ?goal
    ?goal remaining ?remaining
  withdraw
    ?account known goal ?goal
    ?goal remaining ?remaining
```

## Derived combat transition

Authorizes scalar laws, binds their result in a handler, and publishes one atomic multi-state combat change.

Catalog ID: `derived-combat-transition`

```clause
F64
Actor
Move
CombatRules

clamped-between:
  (shape: F64):
    ?value ?lower ?upper ?result
  ?value clamped between ?lower and ?upper as ?result

mode clamped-between given value lower upper yields result: maybe

vitality:
  ?actor shape Actor
  ?vitality shape F64
  ?actor:
    vitality: ?vitality

mode vitality given actor yields vitality: one

destabilization:
  ?actor shape Actor
  ?destabilization shape F64
  ?actor:
    destabilization: ?destabilization

mode destabilization given actor yields destabilization: one

mass:
  ?actor shape Actor
  ?mass shape F64
  ?actor:
    mass: ?mass

mode mass given actor yields mass: one

launch-velocity:
  ?actor shape Actor
  ?launch-velocity shape F64
  ?actor:
    launch velocity: ?launch-velocity

mode launch-velocity given actor yields launch-velocity: one

damage:
  ?move shape Move
  ?damage shape F64
  ?move:
    damage: ?damage

mode damage given move yields damage: one

destabilization-gain:
  ?move shape Move
  ?destabilization-gain shape F64
  ?move:
    destabilization gain: ?destabilization-gain

mode destabilization-gain given move yields destabilization-gain: one

base-impulse:
  ?move shape Move
  ?base-impulse shape F64
  ?move:
    base impulse: ?base-impulse

mode base-impulse given move yields base-impulse: one

launch-growth:
  ?move shape Move
  ?launch-growth shape F64
  ?move:
    launch growth: ?launch-growth

mode launch-growth given move yields launch-growth: one

destabilization-threshold:
  ?rules shape CombatRules
  ?destabilization-threshold shape F64
  ?rules:
    destabilization threshold: ?destabilization-threshold

mode destabilization-threshold given rules yields destabilization-threshold: one

law clamp-lower
  if
    ?lower <= ?upper
    ?value < ?lower
  then
    ?value clamped between ?lower and ?upper as ?lower

law clamp-interior
  if
    ?lower <= ?value
    ?value <= ?upper
  then
    ?value clamped between ?lower and ?upper as ?value

law clamp-upper
  if
    ?lower <= ?upper
    ?value > ?upper
  then
    ?value clamped between ?lower and ?upper as ?upper

derive clamp-lower
derive clamp-interior
derive clamp-upper

magitek-boar
  member of: Actor
blade-two
  member of: Move
combat-rules
  member of: CombatRules

magitek-boar vitality 100.0
magitek-boar destabilization 100.0
magitek-boar mass 1.25
magitek-boar launch velocity 0.0
blade-two damage 14.0
blade-two destabilization gain 35.0
blade-two base impulse 5.0
blade-two launch growth 8.0
combat-rules destabilization threshold 100.0

on probe ?defender
  when
    ?defender vitality ?vitality
  withdraw
    ?defender vitality ?vitality
  include
    ?defender vitality ?vitality + 0.0

on blade-two-hit ?defender
  when
    ?defender vitality ?vitality
    ?defender destabilization ?destabilization
    ?defender mass ?mass
    ?defender launch velocity ?launch
    blade-two damage ?damage
    blade-two destabilization gain ?gain
    blade-two base impulse ?impulse
    blade-two launch growth ?growth
    combat-rules destabilization threshold ?threshold
    (?destabilization + ?gain) clamped between 0.0 and ?threshold as ?next-destabilization
  withdraw
    ?defender vitality ?vitality
    ?defender destabilization ?destabilization
    ?defender launch velocity ?launch
  include
    ?defender vitality ?vitality - ?damage
    ?defender destabilization ?next-destabilization
    ?defender launch velocity (?impulse + ?growth * ?next-destabilization / ?threshold) / ?mass
```

## Relational Nix flake

Selects the compiler-owned Nix vocabulary and describes a development shell entirely through typed focused relations.

Catalog ID: `relational-nix-flake`

```clause
using Nix

clause
  shape: Flake
  description: "Clause development environment"
  inputs
    nixpkgs
      from: "github:NixOS/nixpkgs/nixos-unstable"
    rust-overlay
      from: "github:oxalica/rust-overlay"
      follows: nixpkgs
  development shell
    clause-shell
      system: x86_64-linux
      imports: nixpkgs
      overlays
        rust-overlay
      includes
        rust
          from: "./rust-toolchain.toml"
```

## Symbolic relations compose

Defines absolute value with ordinary guarded laws and a symbolic Reading, then composes two uses in one transition. No formula name selects compiler behavior.

Catalog ID: `composed-scalar-laws`

```clause
F64
Meter

magnitude:
  (shape: F64):
    ?input ?output
  | ?input | = ?output

mode magnitude given input yields output: maybe

law negative-magnitude
  if
    ?x < 0.0
  then
    | ?x | = (0.0 - ?x)

law nonnegative-magnitude
  if
    ?x >= 0.0
  then
    | ?x | = ?x

derive negative-magnitude
derive nonnegative-magnitude

reading:
  ?meter shape Meter
  ?reading shape F64
  ?meter:
    reading: ?reading

mode reading given meter yields reading: one

meter-1
  member of: Meter
meter-1 reading -4.0

on rectify ?meter
  when
    ?meter reading ?x
    | ?x | = ?magnitude
    | (?magnitude - 10.0) | = ?next
  withdraw
    ?meter reading ?x
  include
    ?meter reading ?next
```

## Shared foreign declarations and callable definitions

An explicit `import "nixpkgs.clause"` brings checked foreign types, foreign functions, and exported callable definitions into the consumer's scope. File commands resolve the path relative to that consumer. Imports are direct, and duplicate names reject. The resident API accepts the same finite import context as exact source bytes. Ordinary generic helpers specialize and check their bodies with each exact argument record type, retaining strict argument evaluation.

`clause:test-vectors/authoring/shared-foreign/nixpkgs.clause`

```clause
Package:
  foreign: "nixpkgs"
  type: "Package"

Option:
  foreign: "nixpkgs/lib"
  type: "Option"

Definition:
  foreign: "nixpkgs/lib"
  type: "Definition"

foreign enable-option(?description: Text): Option
  construction: "nix"
  call: "mkEnableOption"
  from: "lib"
  failure: throw

foreign when-enabled<Body: Record>(?condition: Delayed<nix,Bool>, ?body: Body): Definition
  construction: "nix"
  call: "mkIf"
  from: "lib"
  failure: throw

export module<Options: Record>(?options: Options, ?enabled: Delayed<nix,Bool>, ?package: Delayed<nix,Package>)
  {options: ?options,
   config: when-enabled(?enabled, {environment: {systemPackages: [?package]}})}
```

`clause:test-vectors/authoring/shared-foreign/btop.clause`

```clause
import "nixpkgs.clause"

foreign btop(): Package
  construction: "nix"
  get: "btop"
  from: "pkgs"
  failure: throw

foreign enabled(): Bool
  construction: "nix"
  get: "myConfig.modules.btop.enable"
  from: "config"
  failure: throw

export btop-module()
  module({myConfig: {modules: {btop: {enable: enable-option("Enable btop system monitor")}}}}, enabled(), btop())
```

`clause:test-vectors/authoring/shared-foreign/jq.clause`

```clause
import "nixpkgs.clause"

foreign jq(): Package
  construction: "nix"
  get: "jq"
  from: "pkgs"
  failure: throw

foreign enabled(): Bool
  construction: "nix"
  get: "myConfig.modules.jq.enable"
  from: "config"
  failure: throw

export jq-module()
  module({myConfig: {modules: {jq: {enable: enable-option("jq command-line JSON processor")}}}}, enabled(), jq())
```


## Text-key dictionaries

`Dictionary<Value>` keeps one exact value contract for runtime Text keys. `dictionary(key, value)` constructs one entry; keys remain data and never establish a static record field. Delayed Text keys retain their target and incorporate same-target nested values into the delayed dictionary. See clause:test-vectors/authoring/dynamic-user-modules/ for whole zoxide and VIA modules.

```clause
Settings:
  enabled: Bool
  labels: Sequence<Text>

export settings(?name: Text): Dictionary<Settings>
  dictionary(?name, {enabled: true, labels: ["kept"]})

export preserve(?settings: Dictionary<Settings>): Dictionary<Settings>
  ?settings
```

## Static field paths

`path(details.title)` names fixed field segments. A `?path: FieldPath` parameter is specialized at each call; it never accepts runtime Text or becomes a runtime value. `record-at(?path, value)` constructs the exact nested record and `field-at(record, ?path)` checks every selected field. Delayed foreign declarations may use `get: ?path` for a declared static path while keeping their target, external root, result and failure contracts explicit. These complete module sources state the option path once and select the package independently; the shared module meaning remains Clause source.

`clause:test-vectors/authoring/static-modules/nixpkgs.clause`

```clause
Package:
  foreign: "nixpkgs"
  type: "Package"

Option:
  foreign: "nixpkgs/lib"
  type: "Option"

Definition:
  foreign: "nixpkgs/lib"
  type: "Definition"

foreign enable-option(?description: Text): Option
  construction: "nix"
  call: "mkEnableOption"
  from: "lib"
  failure: throw

foreign when-enabled<Body: Record>(?condition: Delayed<nix,Bool>, ?body: Body): Definition
  construction: "nix"
  call: "mkIf"
  from: "lib"
  failure: throw

foreign configured(?path: FieldPath): Bool
  construction: "nix"
  get: ?path
  from: "config"
  failure: throw

foreign package(?path: FieldPath): Package
  construction: "nix"
  get: ?path
  from: "pkgs"
  failure: throw

export module(?enable: FieldPath, ?description: Text, ?package: Delayed<nix,Package>)
  {options: record-at(?enable, enable-option(?description)),
   config: when-enabled(configured(?enable), {environment: {systemPackages: [?package]}})}
```

`clause:test-vectors/authoring/static-modules/btop.clause`

```clause
import "nixpkgs.clause"

export btop-module()
  module(path(myConfig.modules.btop.enable), "Enable btop system monitor", package(path(btop)))
```

`clause:test-vectors/authoring/static-modules/jq.clause`

```clause
import "nixpkgs.clause"

export jq-module()
  module(path(myConfig.modules.jq.enable), "jq command-line JSON processor", package(path(jq)))
```


## Delayed typed function values

`Function<Argument, Result>` inside a delayed contract describes a checked function value. `(?home: Delayed<nix,HomeModuleArguments>) => body` binds the target argument only inside its body. Field selection and application retain exact contracts and target identity; mixed targets reject. Delayed Text interpolation remains target construction. These whole modules preserve outer NixOS username and package references while selecting the symlink function and home directory from the inner Home Manager configuration. Native and JavaScript execution do not admit delayed functions.

`clause:test-vectors/authoring/nested-functions/nixpkgs.clause`

```clause
Package:
  foreign: "nixpkgs"
  type: "Package"

Option:
  foreign: "nixpkgs/lib"
  type: "Option"

Definition:
  foreign: "nixpkgs/lib"
  type: "Definition"

foreign enable-option(?description: Text): Option
  construction: "nix"
  call: "mkEnableOption"
  from: "lib"
  failure: throw

foreign when-enabled<Body: Record>(?condition: Delayed<nix,Bool>, ?body: Body): Definition
  construction: "nix"
  call: "mkIf"
  from: "lib"
  failure: throw

foreign configured(?path: FieldPath): Bool
  construction: "nix"
  get: ?path
  from: "config"
  failure: throw

foreign package(?path: FieldPath): Package
  construction: "nix"
  get: ?path
  from: "pkgs"
  failure: throw

export module(?enable: FieldPath, ?description: Text, ?package: Delayed<nix,Package>)
  configuration-module(?enable, ?description, {environment: {systemPackages: [?package]}})

export configuration-module<Body: Record>(?enable: FieldPath, ?description: Text, ?body: Body)
  {options: record-at(?enable, enable-option(?description)),
   config: when-enabled(configured(?enable), ?body)}

OptionType:
  foreign: "nixpkgs/lib"
  type: "OptionType"

foreign string-type(): OptionType
  construction: "nix"
  get: "types.str"
  from: "lib"
  failure: throw

foreign option<Specification: Record>(?specification: Specification): Option
  construction: "nix"
  call: "mkOption"
  from: "lib"
  failure: throw

foreign configured-text(?path: FieldPath): Text
  construction: "nix"
  get: ?path
  from: "config"
  failure: throw

export text-setting<Specification: Record>(?setting: FieldPath, ?specification: Specification, ?target: FieldPath)
  {options: record-at(?setting, option(?specification)),
   config: record-at(?target, configured-text(?setting))}

export enabled-module<Module: Record>(?enable: FieldPath, ?description: Text, ?module: Module)
  {options: record-at(?enable, enable-option(?description)),
   imports: [{options: ?module.options}],
   config: when-enabled(configured(?enable), ?module.config)}
```

`clause:test-vectors/authoring/nested-functions/fastfetch.clause`

```clause
import "nixpkgs.clause"

Symlink:
  foreign: "home-manager"
  type: "Path"

HomeDirectory:
  homeDirectory: Text

HomeFiles:
  mkOutOfStoreSymlink: Function<Text, Symlink>

HomeLibrary:
  file: HomeFiles

HomeConfiguration:
  home: HomeDirectory
  lib: HomeLibrary

HomeModuleArguments:
  config: HomeConfiguration

export fastfetch-module()
  configuration-module(path(myConfig.modules.fastfetch.enable), "Enable fastfetch system info display",
    {environment: {systemPackages: [package(path(fastfetch))]},
     home-manager: {users: dictionary(configured-text(path(myConfig.modules.users.username)),
       (?home: Delayed<nix,HomeModuleArguments>) =>
         {xdg: {configFile: dictionary("fastfetch/config.jsonc",
           {source: ?home.config.lib.file.mkOutOfStoreSymlink(
             "{?home.config.home.homeDirectory}/code/nixos-config/dotfiles/fastfetch/config.jsonc")})}})}})
```

`clause:test-vectors/authoring/nested-functions/tealdeer.clause`

```clause
import "nixpkgs.clause"

Symlink:
  foreign: "home-manager"
  type: "Path"

HomeDirectory:
  homeDirectory: Text

HomeFiles:
  mkOutOfStoreSymlink: Function<Text, Symlink>

HomeLibrary:
  file: HomeFiles

HomeConfiguration:
  home: HomeDirectory
  lib: HomeLibrary

HomeModuleArguments:
  config: HomeConfiguration

export tealdeer-module()
  configuration-module(path(myConfig.modules.tealdeer.enable), "Enable tealdeer (tldr client)",
    {environment: {systemPackages: [package(path(tealdeer))]},
     home-manager: {users: dictionary(configured-text(path(myConfig.modules.users.username)),
       (?home: Delayed<nix,HomeModuleArguments>) =>
         {xdg: {configFile: dictionary("tealdeer/config.toml",
           {source: ?home.config.lib.file.mkOutOfStoreSymlink(
             "{?home.config.home.homeDirectory}/code/nixos-config/dotfiles/tealdeer/config.toml")})}})}})
```
