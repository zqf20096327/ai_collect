# writ

writ checks plain Clojure against a spec of what the code is for. The spec
is the problem statement written so a machine can check it: signatures for
the public functions, and laws that say what their results mean. It lives
in its own namespace, and the code never mentions writ.

It is built for code an LLM writes. The spec is the intent: what the
program takes, the steps it goes through, which outcome of each step
leads where, and what each step means. An agent, or a person, writes it
first; then the implementation. writ is the gate
between them. Its report says what to fix: the rule that was broken, or
the law that failed, the smallest input that fails it, and the value each
side produced.

A spec is not a test suite. Tests pin down examples: this input gives that
output. A spec states what must hold for every input: the output is
ordered, and it has the same elements as the input. That is the meaning of
a sort, not a sample of it. writ also checks the spec itself. It rejects a
law that any implementation would satisfy, and it reports a function the
laws don't pin down, naming a trivial stand-in that would pass.

The static rules come from [Bend](https://github.com/HigherOrderCO/Bend):
pure code only, recursion that provably terminates, definitions in order,
types that fit. Behaviour is checked two ways. The laws run, through
[test.check](https://github.com/clojure/test.check), on inputs generated
from the spec's types. And writ proves them from the code: by rewriting
and induction, or by running the code on symbolic values and handing the
result to a solver. A proof holds for every input, not the ones a test
happened to try. Every proof is replayed by a small checker before it is
reported, and the solver's answers come with certificates that checker
verifies, so the search is never trusted. The report says which laws are
proved and which are only tested, and a spec can demand proof.

writ runs on [jolt](https://github.com/jolt-lang/jolt).

## The workflow

```
src/my/shop.clj           the implementation: plain Clojure, no writ
test/my/shop_spec.clj     the contract: the header, the graph, laws
test/my/shop_proof.clj    optional: lemmas and hints that help the prover
```

1. Write the header: what the program takes, `:in`, and the outcomes a
   run ends in, `:out`. See [Behaviour specs](#behaviour-specs).
2. Write the graph: one line per step, mapping each outcome of the step
   to the next step or to an outcome of the spec. This is the blueprint
   the code is built from.
3. Say what each step must compute, as laws over the step fns. Sign the
   public fns that are not steps with `ann`, and give a fn whose meaning
   is a property of its result, a sort say, laws of its own (see [An
   example](#an-example)). Ask for proof with `{:require :proved}`.
4. Run the check before any code exists. With no implementation, `check`
   checks the spec alone: the graph's soundness, the types, the examples
   and the laws (see [Before the code](#before-the-code)).
5. Write the implementation as ordinary Clojure: a fn per step, each
   returning `[outcome value]`, routed however suits the code.
6. Run the check. If it fails, the report says what to fix. If a law holds
   but is not proved, help the prover with a lemma or a hint in the proof
   namespace; don't weaken the law.
7. Keep the spec in the test suite, so it gates every change. A spec
   namespace is a clojure.test namespace: the test runner checks it.

A spec written with the retired forms, a `graph` named by a symbol with
a map of rules, `machine`, `invariant` or `flow`, fails with a message
pointing at [the migration doc](docs/migrating-to-behaviour-graphs.md),
and `jolt bin/migrate_behaviour.clj path/to/x_spec.clj` rewrites it.

writ is a test dependency. The spec and the check live on the test
classpath, so production code never loads writ.

Note the quoting. `(spec my.shop)` is a macro inside the spec, so the
target namespace goes in unquoted. `(spec/check 'my.shop-spec)` is an
ordinary fn call, so the spec namespace it checks is quoted.

```clojure
;; deps.edn
{:aliases
 {:test {:extra-paths ["test"]
         :extra-deps {io.github.jlt-commons/writ
                      {:git/url "https://github.com/jlt-commons/writ"
                       :git/sha "<sha>"}}}}}
```

## Behaviour specs

A behaviour spec is the blueprint of a program: what it takes, the
outcomes it ends in, the steps it goes through, and which outcome of
each step leads where. A person or an agent reads the spec and knows
what the program does without reading the code. writ checks that the
code does exactly that, by test and by proof.

The spec does not shape the code. There is no framework: the steps are
ordinary fns, and the code routes between them however it likes, with a
driver fn, with steps that call each other, or with a loop over events.
writ reads each step's outcomes and the routing from the code's source,
and checks both against the graph. Code that would rather not route at
all can hand the graph to `writ.run`, a small executor (see [Running
the graph](#running-the-graph-writrun)).

### A worked example

Selling a ticket: reserve the seat, take the payment, issue the ticket.
The spec comes first:

```clojure
(ns shop.tickets-spec
  (:require [writ.spec :refer [spec graph]]))

(spec shop.tickets
  "Sell a seat to whoever pays for it."
  {:in    {:seat Int, :paid Int}
   :out   {:booked  {:seat Int, :receipt Int}
           :refused Any}
   :entry sell})

(graph
  reserve {:held pay, :taken :refused}
  pay     {:paid issue, :short :refused}
  issue   {:issued :booked})
```

The header says what goes in and the outcomes a run ends in. Each line
of the graph is a step, a fn of the target, and a map from its outcomes
to the next step or to an outcome in `:out`. The first step is the
entry. `:entry sell` names the fn that routes the graph.

The implementation is plain Clojure. Each step returns `[outcome
value]`, and `sell` routes on the tag:

```clojure
(ns shop.tickets)

(def ^:private taken #{1 2})

(defn- reserve [{:keys [seat paid]}]
  (if (contains? taken seat)
    [:taken {:seat seat}]
    [:held {:seat seat :paid paid}]))

(defn- pay [{:keys [seat paid]}]
  (if (>= paid 50)
    [:paid {:seat seat :receipt paid}]
    [:short {:seat seat :owed (- 50 paid)}]))

(defn- issue [{:keys [seat receipt]}]
  [:issued {:seat seat :receipt receipt}])

(defn sell [order]
  (let [[o v] (reserve order)]
    (case o
      :taken [:refused v]
      :held (let [[o2 p] (pay v)]
              (case o2
                :short [:refused p]
                :paid (let [[_ t] (issue p)] [:booked t]))))))
```

`(spec/check 'shop.tickets-spec)` reads the outcomes each step's code
returns and the routes `sell` takes, finds them to be the graph's, and
then runs the laws the graph stands for:

```
writ.spec: shop.tickets-spec against shop.tickets: ok
  5 of 8 laws proved (0 for every input, 5 on particular values); tested (the spec asks for no proof): tickets:reserve, tickets:pay, tickets:issue (each on at least 1000 inputs that met its hypothesis)
```

`tickets:pay` says every input that reaches `pay` gives `:paid` or
`:short`; `tickets:pay:paid` says some input gives `:paid`. The graph's
name in a law is the target's last name. A `sell` that forgets to turn
away a taken seat, and pays for it anyway, here in `shop.tickets-lost`
and checked with `(spec/check 'shop.tickets-spec {:target
'shop.tickets-lost})`, fails before any law runs:

```clojure
(defn sell [order]
  (let [[_ v] (reserve order)
        [o2 p] (pay v)]
    (case o2
      :short [:refused p]
      :paid (let [[_ t] (issue p)] [:booked t]))))
```

```
writ.spec: shop.tickets-spec against shop.tickets-lost: FAILED

`sell` sends reserve's :taken to `pay`, but the graph sends it to :refused: [:refused p], when (= o2 :short), where [_ v] is (reserve order) and [o2 p] is (pay v)
the graph sends reserve's :taken to :refused, but no path of `sell` does
```

The steps here are private. A step, a driver and the defs they read may
all be private: the graph names them as the code does.

### The header

```clojure
(spec target.ns "doc" {:in {...} :out {...} :entry f :depth n})
```

A header with `:in` or `:out` makes a spec a behaviour spec. The doc
string is optional, and `:require`, `:uses`, `:test` and `:baseline`
work as in any spec.

- `:in` is a map of keywords to types: the map the first step takes.
  Inputs of the first step are drawn from it.
- `:out` maps each outcome a run can end in to the shape of its value.
  Every outcome in `:out` must be reached by some edge, and what each
  edge to it carries must have its shape: a law, `g:step:o:out`, per
  such edge (see [The laws](#the-laws-of-a-behaviour-spec)). Give
  `:out` as a vector of outcomes, `[:done :error]`, or leave a shape
  out (`nil`), or leave `:out` out altogether, and writ derives it: the
  outcomes are the keywords the edges reach, and each shape is the one
  writ infers from the code of the steps whose edges reach it, or `Any`
  where it cannot tell, which the plan says.
- `:entry` names the fn that routes the graph, when it is not called
  `run`, `handle` or the target's last name (see [Routing](#routing)).
- `:depth` caps the steps a walked run takes (see [The
  laws](#the-laws-of-a-behaviour-spec)); 10000 unless given.
  `(spec/check 'my.spec {:depth n})` overrides it for one check.

### The graph

```clojure
(graph
  step {outcome target, ...}
  ...)
```

A step is a fn of the target (public or private; a multi-arity fn counts
by its one-argument arity), or another behaviour spec named by its
target namespace. An outcome is a keyword, or a state (below). A target
is the next step or an outcome in `:out`. A step needs no `ann`, and a
fn the graph names, or the fn that routes it, is not reported as
unspecified.

These are checked before anything runs, each reported by the step it is
about:

- every step is a fn of the target;
- every edge leads to a step or to an outcome in `:out`, and every
  outcome in `:out` is reached by some edge;
- every step is reached from the first, and from every step some
  outcome in `:out` can be reached:

  ```
  from step `validate-session` no outcome in :out can be reached: it loops validate-session -> fetch-profile -> validate-session
  ```

- a spec does not contain itself, directly or through other specs;
- the outcomes of each step's code are the graph's ([Outcomes](#outcomes));
- the code's routing is the graph's ([Routing](#routing)).

### Outcomes

A step says which outcome it came to with a tagged return: `[:found
profile]`, `(vector :found profile)`, or a `data` constructor named for
the outcome (`[:NotFound]` for `:not-found`). The value after the tag is
what the edge passes to the next step.

writ reads each step's return paths without running it. It lowers the
fn, follows `if`, `cond`, `case`, `let`, `do`, `loop` and `try` to each
value returned, into the target's own fns the step calls, and through a
local to what it was bound to. A path that throws returns nothing. Every
outcome a path gives must have an edge, and every edge's outcome must be
given by some path:

```
step `validate-session` can return :expired, which has no edge: [:expired {:error :expired}], when (not (seq (:token session)))
step `validate-session` maps :unauthorized, but no return path of its code gives it
```

A step that returns plain values on every path, maps say, is told to tag
its returns or give its outcomes with `outcomes`.

Some paths can't be read: a tag the code computes, as `[(get queues
(:priority msg) :normal) msg]`, or a value from a call writ does not
follow (a fn of another namespace, an argument). Then the step's
outcomes are checked by its laws alone, an edge no path gives is
reported only when every path was read, and the report says so:

```
step `classify`: its outcomes are not read from its code (the tag is computed, (get queues (:priority msg) :normal)); relay:classify and its edges' laws test them
```

**Predicates.** A step whose code returns plain values gives each
outcome a predicate on its result with `outcomes`, a fn form or the name
of a spec fn of one expression:

```clojure
(graph
  find-account {:found check-pin, :unknown :refused}
  check-pin    {:ok :signed-in, :bad-pin :refused})

(defn failed? [r] (contains? r :error))

(outcomes find-account {:found (fn [r] (contains? r :account)), :unknown failed?})
(outcomes check-pin    {:ok (fn [r] (contains? r :user)), :bad-pin failed?})
```

The step's outcome is the one whose predicate holds, and the edge passes
the result itself. `outcomes` names a step of the graph and gives
exactly its outcomes. A driver that tests the result its own way,
`(if (:receipt p) ...)`, is checked against the predicates by a law (see
[Routing](#routing)).

**States.** An outcome may be the name of a refinement or of a `data`
constructor in place of a keyword. The result is in the outcome when it
is of that type:

```clojure
(graph
  settle  {Paid receipt, Due remind}
  receipt {:sent :closed}
  remind  {:sent :chased})

(refine Paid [i {:status Keyword, :amount Nat}] (= :paid (:status i)))
(refine Due [i {:status Keyword, :amount Nat, :owed Nat}] (= :due (:status i)))
```

A state is an outcome predicate written once, as a type, and gets the
same laws. A keyword outcome beside a state needs its own predicate in
`outcomes`.

### Nested specs

A step may be another behaviour spec, named by its target namespace. Its
outcomes are that spec's `:out` keys, and the edges must map exactly
those:

```clojure
(spec writ.spec-demo.enrol
  "Sign a user up, then give them a seat."
  {:in  {:request {:user-id Int, :token String}}
   :out {:enrolled {:email String}
         :refused  (Or {:reason Keyword} {:error Keyword})}})

(graph
  writ.spec-demo.onboarding {:done seat, :error :refused}
  seat                      {:seated :enrolled, :full :refused})
```

The outer spec checks only its own steps; the nested spec is checked in
its own namespace. A spec may not contain itself, directly or through
others.

The outer spec reads the nested one through its interface alone, never
its code: a step after it ranges over any value of the `:out` shape of
the outcome that leads there, refined by any `ensures` on the nested
step. So `enrol:seat` is composed, not walked:

```clojure
(forall [onboarding__done {:profile {:email String, :name String}}]
  (let [out (seat onboarding__done)] ...))
```

An `ensures` on the nested step adds its `:in` as a binder,
`onboarding__done__in`, and the relation as a hypothesis.

What the outer spec says of those steps then rests on the nested spec
keeping its interface: its `:out` laws and its outcome laws. The check
runs the nested spec's own check, reports it, and marks each law that
rests on it:

```
relies on the interface of writ.spec-demo.onboarding, which writ.spec-demo.onboarding-spec checks: it passes, its :out laws 4 tested; 6 laws here rest on it, so hold only as it does: enrol:seat, ...
```

and where that check fails, the outer check fails with it, naming the
laws that stand on nothing (`badge-desk` nests `badge`, whose `lookup`
hands on a number where `:out` promises a `String`):

```
the spec relies on the interface of writ.spec-demo.badge, which writ.spec-demo.badge-spec checks, and that check fails, so what rests on it (badge-desk:hand-over, ...) stands on nothing; fix it first:
```

### Routing

writ finds where the code routes the graph, in one of three places:

- **A driver**: the fn `:entry` names, else a fn named `run`, `handle` or
  for the target's last name that calls a step.
- **The steps**: no driver, and the steps call each other; a step's call
  of another is a transition, and a tagged return ends the step.
- **writ.run**: a fn of the target calls `(writ.run/run 'the.target
  ...)`. The executor follows the graph, so the routing is the graph and
  there is nothing to check; the report and the plan say so.
- **Nowhere**: neither. The caller routes the graph, and there is
  nothing to check.

A driver and the steps may share the routing. In
`test/writ/spec_demo/ticket_relay.clj`, `run` calls `reserve`, and
`reserve`, once the seat is held, calls `pay` itself. Both are read into
one relation, each transition attributed to the fn that makes it, and
what `run` gets back from `reserve` is whatever `reserve` hands on to, so
`run`'s test of `:paid` is a transition from `pay`.

The routing code is read the way the steps' outcomes are: its return
paths, each narrowed by the tests on the way. A test of a step's tag
(`case`, `=`, `cond`) or of its predicates decides which outcomes the
step's result can still have there. Then:

- every transition the code makes must be an edge of the graph, and
  every edge a transition the code makes, else a static error naming the
  path (as in the worked example);
- two fns that send one outcome to different places are a static error
  naming a path of each:

  ```
  reserve's :held goes to `pay` in `reserve`, ..., and to `issue` in `run`, ...
  ```

- the driver's first call of a step must be of the first step;
- the driver passes the first step its input as it was, each later step
  the outcome value of the step before it (the result itself, for a
  step read by predicates), and returns `[outcome value]`, an outcome in
  `:out` with a step's outcome value, else a static error that says how
  it fails (see [The data chain](#the-data-chain-and-frames));
- a test that doesn't decide the outcome, such as a driver's `(if
  (:receipt p) ...)` over a step read by predicates, leaves the route to
  a law, `g:step#route`: over the driver's input, the path's tests never
  meet a result whose edge goes elsewhere;
- a path whose tests read more than the step's result can't be checked,
  and the report names it.

**Loops.** A loop is read round with its bindings' values, and a
collection whose shape the code shows is taken apart whatever its items
are. So a loop that dispatches on a state keyword, on a map of its state
with `cond`, or over a queue of events is read state by state:

```clojure
(defn run [order]
  (loop [state :reserve, x order]
    (case state
      :reserve (let [[o v] (reserve x)]
                 (case o :held (recur :pay v) :taken [:refused v]))
      :pay (let [[o v] (pay x)]
             (case o :paid (recur :issue v) :short [:refused v]))
      :issue (let [[_ v] (issue x)] [:booked v]))))
```

A loop must still terminate. It descends, or has a measure, read off its
guard or given, or else its states bound it: read round, no path through
it comes back to a state it was in within 32 rounds, and every `recur`
in it is on a path. Then its states are finitely many and none repeats,
so it stops. A loop that can come back to a state, such as one that
retries `reserve` on the next seat, is a static error:

```
Writ: `recur` in `run` does not descend: no argument is a structurally smaller part of its own parameter (destructure it, or use dec/rest/next of it under a test); its loop comes back to a state it was in, its bindings [state x] read as before, so its states do not bound it; or give it a :decreases measure (in the fn's `ann`, or a `loop-spec` for a `loop`)
```

**Nested specs.** A driver calls a nested spec by the fn that runs it:
that spec's own driver, or its first step where its steps call each
other. In `test/writ/spec_demo/box_office.clj`, `run` calls
`(desk/sell v)`, the driver of `writ.spec-demo.ticket-desk`, and the
call is the nested step `writ.spec-demo.ticket-desk` of the graph; its
result is tagged with that spec's `:out` keys.

`test/writ/spec_demo/ticket_*.clj` has the ticket sale routed each of
these ways, with its spec beside each: a driver with `case` (`desk`,
`gap`, `detour`), steps that call each other (`chain`), both (`relay`,
`clash`), and loops over a list of steps (`loop`), a state (`state`,
`spin`), a map of it (`turn`) and a queue of events (`queue`).

### The laws of a behaviour spec

Each fn step is two kinds of law:

- `g:step`: every input that reaches the step gives one of its outcomes.
- `g:step:o`, one per edge: some input gives outcome `o`. An edge the
  code never takes for any input fails, even when a path for it exists:

  ```
  law `onboarding-never:parse-request:bad` fails
    the graph says parse-request can give :bad, but no generated input makes it
  ```

A step read by predicates also has `g:step#cases`: no two predicates
hold of one result (`#cases.1`, `#cases.2`, ... with more than two). A
route the code decides by data has `g:step#route` (`#route.1`, ...).
`g` is the target's last name.

**What reaches a step.** The first step's laws range over `:in`. A step
with an `ann` of one parameter ranges over that type. Every other step's
laws range over what reaches it, composed from `:in`: each path from the
first step to it, hop by hop, the upstream step, the test of the edge's
outcome and its value; or, where the steps call each other, the caller's
code path and the argument it passes. So `tickets:pay` is, but for the constructor tags (`:Held`) it also
accepts,

```clojure
(forall [in {:seat Int, :paid Int}]
  (let [r (reserve in)]
    (if (and (vector? r) (= :held (first r)))
      (let [out (pay (nth r 1))]
        (and (vector? out) (contains? #{:paid :short} (first out))))
      true)))
```

an ordinary law, which writ tests and proves, and the kernel route can
check, like any other.

A loop of the graph whose every edge passes on the step's input
unchanged brings nothing new, so the steps on it range over the paths
that don't go round it, with a law, `g:step:o#same`, that the step does
pass its input on.

A loop that changes what it passes round has a root: a step on it with
a type to range over, the first step (`:in`), one with an `ann`, or one
whose inputs keep the shape writ infers for them, round the loop too.
What reaches the root is any value of that type that meets the root's
`at`, the loop's invariant, and the steps after it compose from there.
Two laws show the loop keeps both: `g:root#loop`, that what comes round
to the root from such a value is of its type again, and the root's `at`
law, over `:in` and over what comes round:

```clojure
(graph
  reserve {:held pay, :taken reserve}
  pay     {:paid issue, :short :refused}
  issue   {:issued :booked})

(at reserve (fn [s] (<= 0 (:seat s))))
```

Here `ticket-hunt:pay` ranges over `reserve__in`, any `{:seat Nat, :paid
Int}` with a seat not below 0, and `ticket-hunt:reserve:at` holds
because `reserve` hands on the next seat up.

**Walked runs.** A step that composed paths can't reach is checked by
walking the graph instead: runs from `:in` through the real fns, each at
most `:depth` steps. That happens when a loop that changes the value it
passes round, and has no root, leads to the step, when more than 16
paths lead to it, or when no path from the first step does. Walked laws
are only tested, and the report names each such step:

```
step `circle`: a loop leads to it, circle -> circle, so its laws walk the graph from :in and are only tested
```

Where the steps call each other, a step's result is not its outcome, and
no walk can stand in: such a step has no laws over what reaches it, and
the report says an `ann` of its input gives it some.

A run that reaches `:depth` before an outcome in `:out` passes nothing:
the law it was for is `:inconclusive`, which fails the check at any
`:require`:

```
law `drift:circle` is inconclusive: the run from {:n -1} took 50 steps without reaching an outcome in :out, at step `circle` (raise :depth or check for a loop)
  A run that does not finish neither passes nor fails a law.
```

### Reading the report

The check stops at the static checks first: the graph's own (targets,
soundness, nesting), then the outcomes of the steps' code, then the
routing, then the data chain. Each error names the step or the fn, and the code path. No law
runs until they pass.

Then each law gets a status as any law does (see [Running the
check](#running-the-check)): a step law `g:step` is `:proved` or
`:tested`, an edge law `g:step:o` is an `exists` and is `:witnessed`,
and a law whose walked run was cut off is `:inconclusive`, which fails.
With `{:kernel true}` the composed step and route laws are taken to the
kernel like any other; an edge law, an `exists`, is not attempted, and a
walked law calls writ's own walker, which the kernel route does not
model:

```
writ.spec: shop.tickets-spec against shop.tickets: ok
  5 of 8 laws proved (0 for every input, 5 on particular values); tested (the spec asks for no proof): tickets:reserve, tickets:pay, tickets:issue (each on at least 1000 inputs that met its hypothesis)
  3 of 8 laws checked by writ's kernel
    proved by the kernel, though writ only tested them (3; their status is still writ's): tickets:reserve, tickets:pay, tickets:issue
    not checked, neither proved nor tested by writ (5): tickets:reserve:held, tickets:reserve:taken, tickets:pay:paid, tickets:pay:short, tickets:issue:issued
```

A kernel-checked law keeps writ's status, so it does not meet
`{:require :proved}`.

The lines under the first are notes, which never fail a check on their
own. A behaviour spec adds four:

- `` step `s`: its outcomes are not read from its code (...) ``: the
  outcomes are checked by the laws alone (see [Outcomes](#outcomes)).
- `` step `s`: a loop leads to it, ..., so its laws walk the graph from
  :in and are only tested ``: see [Walked runs](#the-laws-of-a-behaviour-spec).
- `` step `s`: ..., so it has no laws over what reaches it; an ann of its
  input gives it some ``: where the steps call each other.
- `` `f` takes a path whose route writ cannot check, ... ``: a path whose
  tests read more than the step's result.

### What a step computes

The graph says where each outcome leads; laws say what a step computes.
Write them as for any fn, naming the step by its name, private or not:

```clojure
(law a-paid-seat-carries-what-was-paid
  (forall [o {:seat Int, :paid Int}]
    (let [[tag v] (pay o)]
      (=> (= :paid tag) (= (:receipt v) (:paid o))))))
```

### Step laws: ensures, when, changes, at

A step can be given more than its outcomes. Each of these forms is
optional, and each is a law over the inputs that reach the step, the
same ones its outcome laws range over: composed from `:in` through the
steps before it, or walked where those laws walk.

```clojure
(ns writ.spec-demo.signup-spec
  (:require [writ.spec :refer [spec graph ensures when changes at]]))

;; on :found, the profile is the requesting user's
(ensures fetch-profile {:found (fn [s s'] (= (:user-id s) (-> s' :profile :id)))})

;; a session is authorized only when it has a token
(when validate-session {:authorized (fn [s] (seq (:token s)))})

;; finding a profile adds it, and changes nothing else
(changes fetch-profile {:found [:profile]})

;; no request with a negative user id gets as far as the lookup
(at fetch-profile (fn [s] (not (neg? (:user-id s)))))
```

- `ensures` relates the step's input `s` to what it passes on along its
  edge `s'` (the value after the tag, or the result itself for a step
  read by `outcomes`). Give one relation for every outcome,
  `(ensures step (fn [s s'] ...))`, or a map of outcomes to them. Laws:
  `signup:fetch-profile:found:ensures`, or `signup:fetch-profile:ensures`.
- `when` is a guard: the step may give the outcome, and so take its
  edge, only when the guard holds of its input, `(fn [s] ...)`, or of its
  input and result, `(fn [s s'] ...)`. An input that reaches the step
  and gives the outcome while the guard is false is a counterexample.
  It is one way, not an iff, so the code may still refuse where the guard
  holds. Law: `signup:validate-session:authorized:when`. A guard whose
  test is an `and` also gets a law per clause, `...:authorized:when.1`,
  `.2`, ...: some input that reaches the step fails the clause while the
  others hold. A clause that never does rules out nothing the others and
  the graph do not, and fails it. The law itself is the refusal (where
  the guard fails the step does not take the edge), and the edge's own
  law, `g:step:o`, that some input takes it, is the some-value-passes law
  a graph of types' guard has.
- `changes` is a frame: the keys, or paths to keys, of the map the step
  is given that it may change; everything else it passes on as it was.
  A vector for every outcome, or a map of outcomes to vectors. Laws:
  `signup:fetch-profile:found:changes`, or `signup:fetch-profile:changes`.
- `at` says what holds of every value that reaches a step, and
  `(at pred)` with no step says it of every step but the first, whose
  input is `:in` (say that in `:in`'s type). Law: `signup:fetch-profile:at`.

A predicate is a fn form or the name of a spec fn, as for `outcomes`.
`when` is still `clojure.core/when` everywhere but the top level of a
behaviour spec, so referring it costs nothing. A step that breaks one
fails with the input that reaches it:

```
law `signup-slip:validate-session:authorized:when` fails for
  in = {:request {:token "", :user-id -1}}
  validate-session may give :authorized only when (seq (:token s)) holds, but an input that reaches it gives it while the guard is false
```

Where the steps call each other, the laws are read off the code path
that takes each edge: the test of the input on that path, and the
argument it passes on. Where a call of a step gives back what a step it
calls gives, the driver may test it by that step's tag or its
predicates; where two such steps share a tag, a route law is of the
step whose own code gives it. On a nested spec, `ensures` is checked against
that spec's interface alone, over every value of its `:in` and of the
outcome's `:out` shape: if the interface does not promise it, the
outer spec cannot rely on it. `at` on a nested spec is checked over
what reaches it in the outer graph. A guard or frame on a nested spec
belongs in that spec, and is refused here.

### The data chain and frames

What passes between the steps is checked from the code too, before any
law runs.

**What a driver hands on.** The value passed along an edge is the
step's result: the first step gets the driver's input as it was, each
later step the outcome value of the step before it, and the driver
returns an outcome value as it is. A driver that changes it between the
steps is a static error naming the code path and how it changes it
(`test/writ/spec_demo/ticket_forged.clj`):

```
`pad` passes `pay` (assoc v :paid 100), which alters the outcome value of (reserve order), where the graph passes it on as it is: ...
`trim` returns [:refused (select-keys p [:seat])], whose value drops part of the outcome value of (pay v), where the graph passes it on as it is: ...
`forge` passes `pay` {:seat (:seat order), :paid 100}, which holds no step's result: it invents the value the graph passes on to `pay`: ...
`skim` passes `reserve`, the first step, (assoc order :paid 0), not its input as it was: ...
```

The same holds round a loop, into and out of a nested spec, and through
a join (see [Steps that run at once](#steps-that-run-at-once)). If a
step needs something the step before it doesn't pass on, that step
should pass it on, the graph needs a step that computes it, or the spec
lets the driver change it on the way with `passes`.

**What an edge passes on: `passes`.** A driver may change the value
along an edge only as the spec says:

```clojure
;; reserve's hold is handed on with the booking fee added
(passes reserve {:held (fn [v] (assoc v :fee 5))})
```

Per outcome of the step, a fn of its value (or a one-line spec fn of
one argument). The edge then passes on `(f v)`: the next step's laws
range over it, walks and `writ.run` hand it on, and the data chain
reads its shape (`pay` may read `:fee`). A driver that routes the edge
must pass on exactly that, a law per path, `g:reserve:held#passes`,
that for every input taking the path what it passes is `(f v)`; it is
proved where writ's prover can, else tested (`ticket_fee.clj`: `sell`
proves it, `overcharge` and `plain` fail it). An edge with no `passes`
still passes its value on as it is. `ensures` and `changes` stay about
the step's own value; an `:out` law is about what the edge passes on.
`passes` names a fn step's outcome whose edge goes to a step or an
`:out` outcome, not a join (a join's steps hand it their values as they
are). Where a step routes the edge in its own code, calling the next
step or ending the run, it passes on what its code hands on, so a
`passes` there is a static error. The plan shows it on the edge,
`:held -> pay, passing on (assoc v :fee 5), v its value`.

**What a step reads.** Every key a step reads of its input, `(:k in)`,
`(get in :k)`, `(get-in in [:k ...])` or through destructuring, must be
brought by something that reaches it: `:in`, for the first step, or the
value an edge into it passes on, whose shape writ infers from the
upstream step's code, or takes from a nested spec's `:out`. So must
every key of a nested spec's `:in`. A key that nothing reaching the step
brings is a static error (`ticket_dropped.clj`'s `reserve` passes on the
seat alone):

```
step `pay` reads :paid of its input, but nothing that reaches it brings :paid: reserve's :held passes on {:seat Int}; it reads it in ...
```

A key only some paths bring is taken to be optional. A read with a
default, `(get in :k 0)`, needs nothing. A join passes on a shape too:
`(Tuple U O)` of its steps' `:ok` values (each column's, for a
combination), else the value of the step whose outcome it gives, so a
read of an item of a vector input, `(:k (nth in 0))` as `[[user os]]`
destructures it, is checked against it:

```
step `render` reads :email of item 0 of its input, but nothing that reaches it brings it: (join fetch-user fetch-orders)'s :ok passes on (Tuple {:name Any} Any); ...
```

A value writ cannot shape (an item it cannot tell, a call it does not
read) leaves the reads of it unchecked, and the plan says which.

**Frames.** A step's frame, per outcome, is what it changes of the map
it is given, read from each return path tagged with that outcome: the
keys it `assoc`s, `dissoc`s or `update`s, the paths it `assoc-in`s or
`update-in`s, the keys a `merge` of a literal map writes, and, for a new
map, the keys whose value is not the input's own and the keys of the
input's inferred shape it leaves out. The plan shows it:

```
    fetch-profile  fn `fetch-profile`
      ...
      reads :user-id, each brought by something that reaches it
      frame, what it changes of the map it is given, read from its code
        :found: :profile
        :not-found: :error, :token, :user-id
```

A `changes` cap is held to the frame: a step whose code changes a key
the cap does not let it is a static error, here for
`signup-slip-changes`:

```
`changes fetch-profile` lets it change only :profile when it gives :found, but its code changes :token: [:found (assoc (dissoc session :token) :profile p)], when ...
```

and its law, `g:step:o:changes`, still runs, composed from `:in`, so
writ may prove it and the kernel route can check it. Where writ cannot
read the frame (a `merge` of a map a helper builds, a value from a
call), the frame is the whole value, the plan says why, and the law
alone checks the cap (`signup_blend_spec.clj`). Without `changes` the
frame is shown, not checked: cap it where it matters.

`calls` with chains (see [Data paths](#data-paths)) still checks the path
data takes inside one fn, a step's own code included.

### Properties over whole runs

A run of the graph goes from the first step to an outcome in `:out`,
step by step. A temporal pattern says what every run must do: the
Dwyer patterns, each read as English.

```clojure
(ns writ.spec-demo.signup-runs-spec
  (:require [writ.spec :refer [spec graph never always once before after leads-to]]))

;; the spec and graph of signup, as in the step laws above

;; every run to fetch-profile passes validate-session first
(before validate-session fetch-profile)
;; once a profile is found, the run does not err
(never :error (after :fetch-profile/found))
;; every run ends
(leads-to parse-request (or :done :error))
;; no negative user id reaches the lookup
(never (fetch-profile (fn [s] (neg? (:user-id s)))))
;; a run that looks up user 1 ends in :done
(after (fetch-profile (fn [s] (= 1 (:user-id s)))) :done)
```

- `(never p)`: no run meets `p`. `(never a b)` is `b` never after `a`.
- `(always p)`: every step a run enters meets `p`.
- `(once p)`: every run meets `p`.
- `(before a b)`: no run meets `b` without having met `a` first.
- `(after a b)`: every `a` is followed by a `b`, on every run that
  finishes.
- `(leads-to a b)`: as `after`, and the run must get there: where a loop
  may avoid `b` for ever, the graph can't keep it, and its law walks
  runs, where one that goes round until `:depth` is inconclusive.

An event names points of a run: a step, entering it (`fetch-profile`);
a step's outcome, `:fetch-profile/found` (for a nested spec,
`:app.payment/paid`); an outcome in `:out`, the run ending there
(`:done`); `(or e ...)`; `(e pred)`, where `pred` holds of the value
there (the step's input, the value an outcome passes on, or the value
the run ends with); and `(fn [v] ...)`, any point whose value meets it.
A predicate is a fn form or the name of a spec fn, as for `outcomes`.

A pattern takes a scope as its last argument: `(globally)`, the
default; `(before r)`, the part of a run before its first `r`, counted
only if `r` comes; `(after q)`, from the first `q` on; `(between q r)`,
each part from a `q` to the next `r`, counted when `r` comes; and
`(after q :until r)`, the same, counted also when no `r` comes.

**What the graph decides.** writ first runs each pattern over the graph
alone, a predicate taken to be either true or false wherever it is
asked. A pattern no path of the graph breaks holds, and the report
notes it; it is no law, but it is an obligation. One that every way to
an edge breaks, whatever the values, is a static error with the run,
since the edge's own law says some input takes it:

```
pattern `signup#never`, (never :error (after :validate-session/authorized)), is broken by the graph whatever the values: parse-request :ok -> validate-session :authorized -> fetch-profile :not-found -> :error
```

**What the values decide** is a law, `g#kind` (`g#kind.1`, `g#kind.2`,
... with more than one of a kind). Where the steps a run may break the
pattern at compose from `:in`, as the step laws do, the law runs each
path from `:in` with the pattern's monitor beside it, made when the law
is: a predicate becomes a test of the value, and the law asks that no
edge on the path breaks the pattern. It names the target's fns and the
spec's predicates only, so writ may prove it and the kernel can check
it. Where a loop that changes its value, or a nested spec, leads to such
a step, or `leads-to` may wait round a loop, the law walks runs from
`:in`, at most `:depth` steps, and is only tested; the report says
which. A law that fails shows the run its input takes:

```
law `signup#after` fails for
  in = {:request {:token "", :user-id 1}}
  every run must meet (after (validate-session (fn [s] (pos? (:user-id s)))) :done), and one does not
  the run: parse-request :ok -> validate-session :unauthorized -> :error
```

The verdict on a walked run has three values. A run that finishes
holds the pattern or breaks it. A run cut off at `:depth` is decided
only if every way it could go on agrees: one that has already met
`(never p)`'s `p` breaks it, one still waiting on `leads-to`'s second
event is `:inconclusive`, which fails, and is never a pass:

```
law `spiral#leads-to` is inconclusive: the run from {:n -1} took 50 steps without reaching an outcome in :out, at step `circle` (raise :depth or check for a loop)
```

Where the steps call each other, a run is not a walk of the graph:
what the graph decides still holds, and the rest are not checked, with
a note. The plan lists each pattern and how it is checked.

### The plan and the diagram

`(spec/plan 'my.spec)` prints a behaviour graph from what the check
reads, and runs nothing: the interface; each step, with the fn or spec
it binds to, where each outcome leads, how its outcomes are read (the
tags its code returns, `outcomes` predicates, types, or computed and so
left to the laws), the keys it reads and its frame per outcome (see [The
data chain](#the-data-chain-and-frames)), and the laws it gets, each with what it says and
whether it is composed from `:in` (so it may be proved) or walks runs
(so it is only tested), and why; the routing (a driver, the steps
calling each other, both, or nowhere) and the routes it leaves to laws;
the temporal patterns, and whether each holds over the graph, is a law
composed from `:in`, or walks runs; the loops in the graph and in the
routing code, and how each is shown to stop; and the static errors, if
any. With no code yet it shows the
graph alone. For the ticket graph routed by a loop over its state:

```
behaviour graph `ticket-state`
  in: {:seat Int, :paid Int}
  out
    :booked   Any
    :refused  Any
  steps
    reserve  fn `reserve`, the first step
      :held -> pay
      :taken -> :refused
      outcomes: the tags its code returns, :held and :taken
      laws over :in, composed, so they may be proved
        ticket-state:reserve        every result is in one of its outcomes, :held or :taken
        ticket-state:reserve:held   some input gives :held
        ticket-state:reserve:taken  some input gives :taken
    pay  fn `pay`
      ...
      laws over what reserve passes on, composed from :in (1 path), so they may be proved
      ...
  routing: the driver `run`, found by its name; every edge is a route it takes, and it takes no other
  loops
    `run` loops over its states, which bound it: no path through it comes back to a state, so it stops
```

`(spec/mermaid 'my.spec)` draws a behaviour graph as a mermaid
`stateDiagram-v2`: each step a state, each edge labelled with its
outcome, each `:out` outcome a final state, and a nested spec a
composite state holding its own graph.

### Steps that run at once

`(all a b ...)` as an edge's target starts its steps at once; `(join a b
...)` is the step that waits for them. `(any a b ...)` races them: the
run goes on from the first to finish, by that step's own edges.

```clojure
(graph
  start                          {:ok (all fetch-user fetch-orders), :bad :failed}
  (join fetch-user fetch-orders) {:ok render, :error :failed}
  render                         {:ok :done})
```

A step a join names has no edges of its own: each of its outcomes leads
to the join.

By default a join gives `:ok` when every step it joins gives `:ok`, and
passes on the vector of their values; else it gives the first other
outcome, in join order, and passes on that step's value. A combination
names each outcome by the outcomes of its steps, `_` for any:
`(join [a b] {:ok [:ok :ok], :partial [:ok :error], :error [:error _]})`,
and passes on the vector of values for every outcome.

The graph is checked when it loads: every branch an `all` starts must
reach its join (and only that join), each step it joins on its own
branch, no step reached from outside its branch, no branch leaving for
an `:out` outcome, and no join after an `any`. A branch of `all` runs
fns of the target, not nested specs.

Routing reads futures, `future-call`, `pmap`, `pcalls`/`pvalues`,
core.async `thread`/`go` with `<!!`/`<!`, and plain sequential calls the
same way: how the code schedules the steps is read away, and what it
does with their results is checked against the join. Code that passes on
both values where the join can give `:error` with one step's value, or
swaps them, is refused. `alts!!` over a vector of channels is read as a
race, the code going on from each step in turn, and so are futures that
deliver to one promise and a deref of it:

```clojure
(let [answer (promise)]
  (future (deliver answer (mirror-a v)))
  (future (deliver answer (mirror-b v)))
  (let [[o v] @answer] ...))
```

That is read as a race only when nothing else can happen: the promise
is a `let`'s, every delivery is the whole of a future (or core.async
`thread`/`go`) that is a binding or a statement of the `let`, and it is
derefed once, plainly, after every delivery. A promise delivered to
outside a future, derefed twice or with a timeout, or passed elsewhere
is effect code, and refused as before. A deref with a timeout is never
read as the value it waits for.

A join is read in a driver, or in the step whose edge starts its steps
where the steps call each other: that step calls each step it joins,
and then either calls the step after the join with what the join passes
on, or returns `[o value]` tagged with the join's outcome `o`, ending
the run where the graph sends it (`profile_page_steps.clj`). What it
passes on is held to the join as a driver's is, the join's edge laws
are read off its code paths, and the steps after the join compose
through its call of them. A step must start every step an `all` or
`any` on its edge names.

The laws of the steps after a join compose from `:in` through each
branch, run one after another, and their results combined, so the kernel
route can prove them; the order the branches run in does not change what
pure steps give. Walked runs fan out over `any`, one run per step that
may finish first. A temporal pattern in a graph with steps at once is
read on every order the branches may run in. Statically, over the
interleavings of the graph. As a law, composed from `:in` as in a graph
without them: each branch runs once on the fork's value, every way
through it, and the monitor is stepped over every merge of the
branches' positions that keeps each branch's order, then the join's
outcome; for `any`, each step as the first to finish, over every order
of the steps it may have started by then. The law names the steps and
the predicates only, so writ may prove it and the kernel can check it.
Where that is more than 512 orders, a branch loops, or an `any` races
more than 4 steps, the law walks runs instead (tested only), each read
over every merge of its branches. A failure shows one breaking order.
`plan` and `mermaid` show forks, races and joins.

### State the steps share

Steps that keep state in atoms, refs or volatiles declare them with
`vars`, a map of each var of the target to the shape of its value. The
graph's state is then the step, the value it was given and the vars,
as a TLA+ spec's state is its variables:

```clojure
(ns shop.drawer-spec
  (:require [writ.spec :refer [spec graph vars ensures changes at]]))

(spec shop.drawer {:in {:kind Keyword, :amount Int} :out {:done Any, :rejected Any} :entry ring})

(graph
  classify  {:sale take-cash, :refund give-cash, :bad :rejected}
  take-cash {:paid :done}
  give-cash {:refunded :done, :short :rejected})

(vars {cash Nat, sales Nat})

;; of four arguments, an ensures relates the vars before (v) and after (v')
(ensures take-cash {:paid (fn [s s' v v'] (and (= (:cash v') (+ (:cash v) (:amount s)))
                                               (= (:sales v') (inc (:sales v)))))})

;; a frame names the vars the step may update as well as the keys
(changes take-cash {:paid [:drawer cash sales]})
(changes give-cash {:refunded [:drawer cash], :short []})

;; of two arguments, an at reads the vars as the step is entered
(at give-cash (fn [s v] (pos? (:amount s))))
```

- writ reads, through the call graph, what each step reads and updates
  of the vars (quint's effect modes: pure, view, action). A step that
  updates a var twice is read in order, as one step that composes the
  updates. Code it cannot read that way (a var passed as a value, a
  watch, a loop or a fn literal that touches a var, an agent) is named
  in the report; its laws are still tested, but the kernel route does
  not check them.
- Every law ranges over the vars too: they are drawn from their shapes,
  set for the law's run, and put back after, so a check leaves the
  program's state as it found it. Each step that may update a var gets
  `g:step:vars`, that it leaves each var of its shape.
- A frame that leaves out a var the step's code updates is a static
  error; one per outcome leaves the var to the law. A var the target
  holds and `vars` leaves out, a name that is no reference, or a value
  not of its shape is an error too.
- Each var must be a cell of its own, which only the ops on it change:
  a reference with a validator or a watch (one added as the namespace
  loads counts), two vars holding the same reference, or a reference
  inside a var's value is refused, by the static check, the kernel
  route and a recorded run's replay alike. A step that changes state
  the vars do not name (an atom elsewhere, even one a var aliases) is
  read as touching the vars in a way writ cannot say.
- With `{:kernel true}` a law over the vars is stated of the code
  rewritten to pass the vars as a map (`(f x st)` gives `[value st']`)
  and checked by writ's kernel like any other; what the rewrite cannot
  model is refused, so the law keeps writ's status.
- Steps at once: two branches of an `all` may share a var only to read
  it, and a step an `any` races may update none. Laws over one
  interleaving of the branches then hold of every interleaving; anything
  else is refused, as is a fork whose steps touch the vars in a way writ
  cannot read.
- A loop whose steps pass their input on unchanged but update a var
  does not count as passing its state on: the steps on it range over
  every round.
- `writ.run` records the vars at each step (named in the trace's
  `:vars`, each a symbol key of a step's states), and `recorded` holds the vars' laws to those values and
  replays a step that only updates declared vars, with the vars set as
  they were when it was entered, rather than skipping it as effect
  code.

### Events from outside: on

A graph so far says what the code does. A system also waits on things
it does not choose: a courier collects a parcel, a customer cancels, a
process asks for a lock. `on` declares them, the way a TLA+ spec's Next
is a disjunction of actions, each a guard and an effect:

```clojure
(ns shop.courier-spec
  (:require [writ.spec :refer [spec graph on never before]]))

(spec shop.courier
  {:in  {:items Int}
   :out {:delivered {:items Int, :courier Keyword, :shipped Bool}
         :refused Any, :cancelled Any}})

(graph
  pack  {:packed await, :empty :refused}
  await {:collected ship, :lost :refused}   ; a wait step: no fn, only events
  ship  {:shipped :delivered})

(on await
  {:collected {:with {courier #{:post :van}}
               :by   (fn [v {:keys [courier]}] (assoc v :courier courier))}
   :lost      {:when (fn [v] (> (:items v) 10))}})

(on [pack await] {:cancel :cancelled})     ; from a set of steps; :any for all

(never (ship (fn [v] (nil? (:courier v)))))
```

`(on from {:with {p set}}? {event target-or-spec})`, `from` a step, a
vector of steps or `:any` (statecharts' root-level `:on`). An event is
`{:to :when :by :with}`: `:to` where it leads (an outcome of `:out` or a
step), `:when` its guard, a fn of the value (and of the parameters),
`:by` what it passes on, `:with` its parameters, each drawn from a set:
`#{...}`, `(interval a b)`, `(cross s t)`, `(powerset s)`, `(maps-of s
t)`, `Int`, `Nat`, or a `(fn [v] set)` of the state, quint's `nondet x
= S.oneOf()`. An `on`'s own `:with` is drawn once for all its events,
as quint's `nondet p = procs.oneOf(); any { a(p), b(p) }`.

A step whose every outcome is an event of an `on` naming it, with no
`:to`, is a wait step: it has no code, and the graph's row says where
each event leads. An event at a step with code is one more action
there: the run takes the step's code or the event. A header with `:out
{}` is a spec whose runs never end, as a TLA+ spec's do; its `:in` may
be a literal state (`{:at :idle :entries 0}`), quint's `init`.

The check adds:

- `g:step:event`, some input's run takes the event there (witnessed);
- `g#deadlock`, when the graph has wait steps: no run reaches one where
  no event is enabled (tested);
- the patterns over runs the environment moves: for each input every
  state a run reaches is searched, breadth first, when every parameter
  is drawn from a set of at most 100 values and there are at most 20000
  states, and a failure shows the shortest run; otherwise 16 runs per
  input are sampled, each event chosen as quint's simulator chooses
  (`any` shuffles the actions and takes the first enabled, `oneOf`
  retries other values when the body is false). Both are tested, not
  proved. The steps' own laws stay proved where they were; a step an
  event leads to has what reaches it sampled from runs, so its laws are
  walked.

`writ.run` takes `:env`, a fn of `{:step :value :events}` giving nil
(the step's code runs) or `[event params]`, checked against the `on`
(the event is there, its parameters are in their sets, its guard
holds), or `:simulate` with a `:seed`. The trace marks an event
`:env true` with its `:with`. `recorded` checks the same of each event
a run holds, and that what it passed on is what `:by` makes; it does
not replay an event. `plan` lists the events under `environment`;
`mermaid` labels an event's edge `(event)` and a wait step `(waits)`.

### Invariants by induction

`invariant` says what holds in every state a run reaches: the value a
step is entered on, the vars, and the value a run ends with in an
outcome of `:out`. It is proved by induction over the graph, so a loop
that runs a thousand times is covered by one law per transition:

```clojure
(ns writ.spec-demo.inv-tick-spec
  (:require [writ.spec :refer [spec graph vars invariant ann]]))

(spec writ.spec-demo.inv-tick {:in {:n Int} :out {:done Any, :refused Any} :entry count-down})

(graph
  start {:go tick, :bad :refused}
  tick  {:more tick, :stop :done})

(vars {total Nat})
(ann tick [{:n Int} -> Any])

;; of every step entered: of the value, (fn [s] ..), or of it and the vars, (fn [s v] ..)
(invariant even-total (fn [s v] (even? (:total v))))
;; per position: steps, and outcomes in :out
(invariant counting {tick (fn [s] (<= 0 (:n s)))})
;; not inductive alone: proved over its conjunction with even-total
(invariant never-three (fn [s v] (not= 3 (mod (:total v) 4))) :by [even-total])
```

- The obligations, one law each: `g#invariant:name:init`, that the first
  step's inputs, with the vars as the target's source gives them
  (`(def total (atom 0))`), meet it; and `g#invariant:name:step:outcome`
  for each transition into a position it claims, that from any value and
  vars meeting it (and its `:by`) at the step, the transition reaches a
  state meeting it. A fork has one per branch, a join one for the whole
  join from the fork's source, an `any` one per step it races, and a
  nested spec one over every value of the outcome's shape its interface
  gives. `:by` names other invariants of the spec, or predicates.
- `g#invariant:name` runs the graph from generated inputs, within
  `:depth` steps, and checks every state the run enters. It finds a real
  violation; the obligations prove the rest.
- A failing obligation is a counterexample to induction: a state that
  meets the invariant, from which the transition breaks it, which no run
  is shown to reach. The report shows it as a trace (`:meta {:source
  :induction :kind :cti :reachable :unknown}`) and says to strengthen it
  with `:by`. A failing runs law is a real violation, shown as the run
  (`:kind :violation :reachable true`). The report's `:invariants` gives
  each one's verdict: `:proved`, `:tested`, `:not-inductive`,
  `:violated` or `:unproved`.
- With `{:kernel true}`, writ's kernel checks that the obligations make
  it an invariant of every reachable state: Quint's `holds%`, over
  Veil's reachable states (`writ.lean.reachable`). It is kernel-checked
  only when each obligation is as well; otherwise the report names the
  ones that are not.
- The induction is over the graph's transitions, so it says something of
  the code only if the code takes those and no other. An invariant is
  `:proved` only when its obligations are and so are the routing laws it
  rests on (a step giving only its outcomes, `#route`, `#cases`,
  `#loop`, `#same`, `#passes`); the summary lists them. A tested one, or
  a spec with no `:entry`, makes it at most `:tested`; a failed or
  unreadable route, or a driver that updates a var outside the steps,
  leaves it `:unproved`.
- What it cannot state it leaves unproved, saying why: a step with no
  type to range over (give it an `ann`), a nested spec in a spec with
  vars, a fork whose branches update the vars.
- An event from outside (`on`) is a transition too,
  `g#invariant:name:step:event`: for every value of its parameters, each
  drawn from its set, where its guard holds, what its `:by` makes meets
  the invariant. A wait step has no fn, so `(ann wait [State -> Any])`
  gives the type its states range over. An event drawing from `Int` or
  `Nat`, or a spec with vars, leaves the invariant unproved. Veil's lock
  (`safe`), semaphore (`mutex` by `freeWhenEmpty`) and ballot are ported
  this way (`test/writ/spec_demo/*_inv_spec.clj`).

### Invariants by model checking

An invariant that is true of every run but not inductive, such as Quint's
`lockMutexOnly`, fails induction. `model-check` proves it another way: it
searches every state the runs reach, then checks that set as the
inductive invariant.

```clojure
(ns writ.spec-demo.two-phase-mc-spec
  (:require [writ.spec :refer [spec graph on invariant model-check]]
            [writ.spec-demo.two-phase :as tp]))

;; spec, graph and `on` events as in two_phase_spec.clj, then:
(invariant consistent {system (fn [s] (not (and (some #{:committed} (vals (:rm s)))
                                                (some #{:aborted} (vals (:rm s))))))})

(model-check {})
```

- The search runs in Jolt and is untrusted, as proof search is. It is a
  breadth-first search over the graph's transitions. Each step runs its
  code, and each `on` event runs with every value its parameters draw.
  The vars are part of the state. It starts from the first step entered
  on each value of `:in` (or on `:inputs`), with the vars set to their
  initial values. Options:
  - `:constraint`: Quint's state constraint. It is `(fn [s] ..)`,
    `(fn [s v] ..)`, or a map of them by step.
  - `:max-steps`: Quint's `--max-steps`.
  - `:max-states`: a cap on the number of states.
  - `:chunk`: how many states each certificate law covers. The default
    is 64.
- Each invariant gets one of these verdicts:
  - `:violated`: a reachable state breaks it. The report gives the
    shortest run to that state as a writ trace. Before the run is
    reported, every move is replayed against the spec: an event by its
    `on`, a step by running its code again.
  - `:inconclusive`: the search was cut short, by a bound or by a
    constraint that left out a successor. The invariant holds of every
    state the search saw.
  - `:proved` or `:tested`: the search saw every state, and the laws of
    the certificate hold. The certificate laws are `g#model:inv:..`,
    which are #104's obligations with the invariant strengthened by
    membership in R. There is one law for the first step over its type,
    and one per transition and chunk of R, an `every?` over the chunk.
    With `{:kernel true}`, the kernel checks each law by evaluation
    (`rfl`) and checks that together they give `holds%` over the same
    transition system as the induction. The verdict rests on the routing
    laws exactly as the induction's does.
  - `:unproved`: a fork, a nested spec, a law that failed, or a search
    with nothing to start from. The report says which.
- A search started from `:inputs` says nothing of the first step's other
  inputs, so its verdict is at most `:tested`.
- The report's `:model-check` gives the state count, Veil's metrics
  (`:distinct-states`, `:states-found`, `:diameter` and per-action
  `:states-generated`), how the search ended, and deadlocks as traces.
- Each part is ported from Quint (Apache-2.0, Copyright 2022 Informal
  Systems): the state constraints, the bounds and the metrics from its
  Veil model checker, and the certificate from Veil's
  `invariant_of_inductive`. `test/writ/spec_demo/*_mc_spec.clj` holds the
  ports. two_phase_commit_ok gives Veil's 288 states and its per-action
  counts (writ also counts the state before `init`, so 289). The bug
  version gives Veil's violation, a commit and an abort.
### Fairness and liveness: temporal

`temporal` states what every behaviour eventually does, with TLA+'s
meaning as Quint gives it: a behaviour is an infinite sequence of
states (a step entered with a value, or an outcome in `:out` it ended
in), each the one before's successor by a step's code or an `on` event,
or the same state again. Any state may stutter forever unless fairness
forbids it, so a property that needs progress names the fairness it
assumes:

```clojure
(ns writ.spec-demo.quint-leads-rank-spec
  (:require [writ.spec :refer [spec graph ann fair temporal]]))

(spec writ.spec-demo.quint-leads-rank {:in {:n Int} :out {} :entry count-round})

(graph
  init {:ready tick}
  tick {:next tick})

(ann tick [{:n Int} -> Any])

;; every property assumes these: WF of the init step
(fair :weak init)

(temporal zero-leads-to-two
  (leads-to (fn [s] (= 0 (:n s))) (fn [s] (= 2 (:n s))))
  ;; this one's own fairness: WF of a step, an event, or an or of them
  :fair [[:weak (or init tick)]]
  ;; and its proof: a rank, a natural number, that no step raises, that a
  ;; step of :via lowers, within a region the behaviour stays in until q
  :via (or init tick)
  :within (fn [s] (contains? #{0 1} (:n s)))
  :rank {init (fn [s] 2) tick (fn [s] (- 1 (:n s)))})
```

- Formulas: `(eventually q)`, `(leads-to p q)`, `(infinitely-often q)`
  (or `(always (eventually q))`) and `(always p)`. A predicate is a step
  (the run is at it), an outcome in `:out`, `(fn [s] ..)`, `(step pred)`,
  `(or ..)`, `(and ..)`, `(not ..)` or `(enabled a)`.
- Fairness is `:weak` (WF: an action enabled from some point on is taken
  infinitely often) or `:strong` (SF: one enabled infinitely often is).
  An action is a step (its code), an event `:e` (from any wait step),
  `[step :e]`, or `(or a b ..)`. A step that leaves the state as it was
  is no step of the action, so a no-op's fairness forces nothing. `(fair
  :weak a)` holds for every property, and so does an event's own,
  `{:when .. :by .. :fair :weak}` in its `on` map.
- `g#temporal:name` searches every state the fair behaviours reach from
  each input (each event with every value of its parameters), as TLC and
  Veil's checker do. A fair lasso that breaks the property is a real
  failure: the law's run is the lasso (`:meta {:source :search :kind
  :lasso :reachable true}`, `:loop` the index of the state it returns
  to). None, within the 1000 states searched from an input, leaves it
  tested, never proved.
- With `:rank` it is proved by Quint's rules (`wf1_inv`,
  `leads_to_by_rank`, `eventually_of_leads_to_not`), one law per
  obligation: `g#temporal:name:rank:t` and `:fair:t` per transition,
  `:enabled:pos` per position, `:within:pos` when it gives a region. The
  kernel checks that they make the property hold of every fair behaviour
  (`writ.lean.temporal`), and it is `:proved` only when every obligation
  is, and the routing laws it rests on, as an invariant's induction. The
  report's `:temporals` gives each one's verdict: `:proved`, `:tested`,
  `:violated` or `:unproved`, with the reasons.
- What a rank cannot state leaves it unproved, saying why: a fork, join
  or nested spec, a spec with vars, `(enabled a)` in its predicates, a
  position with no type, no fairness, or several and no `:via`. The rank
  ranges over every value of a position's type, not only reachable ones.

### Running the graph: writ.run

`writ.run` is an executor for code that would rather not write routing.
`(writ.run/run 'shop.tickets resources order)` loads the spec of
`shop.tickets` (as a nested step is found) and follows its graph from
the first step: it calls each step on what the edge before it passes
on, reads the outcome as the check does (a tagged result, `outcomes`
predicates, a state), takes that outcome's edge, and returns `[outcome
value]` when the run reaches an outcome in `:out`.

```clojure
(ns shop.tickets
  (:require [writ.run :as run]))

;; reserve, pay and issue as in the worked example

(defn sell [order]
  (run/run 'shop.tickets nil order))
```

- A nested spec is run as a step, by its own graph.
- `(all a b)` starts each branch in a future and the join combines
  their outcomes as the spec says; `(any a b)` races its steps and goes
  on from the first to finish.
- A loop goes round until it leaves; `:depth` caps the steps of a run
  (no cap by default), and a run past it stops with an error.
- A step whose result is tagged with an outcome that has no edge, or
  is in none of its outcomes, stops the run with an error naming the
  step and the result:
  `` step `pay` of shop.tickets returned [:lost {}]: outcome :lost has no edge in the graph, whose edges from it are [:paid :short] ``.
- Steps stay one-argument fns, so the check reads them as it reads any
  step. `resources` (a connection, a clock, a config) is bound to
  `writ.run/*resources*` while the run is, in its futures too.

A routing check finds the fn that calls `writ.run/run` with the target
and reports that the routing is the graph; nothing is read from it.
Nothing in writ requires `writ.run`, and a spec never asks for it.

**Traces.** Every run makes a trace. It rides on the result,
`(writ.run/trace-of r)`, and is given to the `:record` option, a fn,
else to `writ.run/*record*`. A trace is in writ's one trace format
(below), the same one a failing law's run and a recorded run are in.

`(writ.run/record-runs "test/runs/tickets.edn" #(run-the-app))`
appends every run the thunk makes to an EDN vector, for `recorded`
(see [Recorded calls](#recorded-calls)) to hold to the spec. A run
written by hand, or by code that routes its own graph, in the same
format is checked the same way.

### The trace format

Wherever writ shows or reads a run of a behaviour graph, it is one EDN
value, `writ.trace`: a run `writ.run` made, the run a failing law's
counterexample takes (a law result's `:run`), the path through the
graph that breaks a pattern whatever the values, the loop a `leads-to`
may wait round forever, and the runs a `recorded` file holds. Its shape
is that of the Informal Trace Format Apalache and Quint write, in EDN
rather than JSON, so values keep their own types and need no encoding:

```clojure
{:writ/trace 1
 :meta {:source :writ.run, :kind :run, :target shop.tickets,
        :in {:seat 5, :paid 60}, :end [:booked {:seat 5, :receipt 60}]}
 :vars []
 :states [{:kind :step, :step reserve, :value {:seat 5, :paid 60}}
          {:kind :outcome, :step reserve, :outcome :held, :value {:seat 5, :paid 60}}
          {:kind :step, :step pay, :value {:seat 5, :paid 60}}
          {:kind :outcome, :step pay, :outcome :paid, :value {:seat 5, :receipt 60}}
          {:kind :end, :out :booked, :value {:seat 5, :receipt 60}}]
 :loop nil}
```

A state is a step entered (`:kind :step`), the outcome it gave
(`:kind :outcome`), the outcome of the spec the run ended in
(`:kind :end`, `:out o`), or `{:kind :par :branches [[state ...] ...]}`,
the branches of an `all` or the steps an `any` raced. A join's outcome
follows its branches as `{:kind :outcome :step a&b :outcome o}`; a
nested spec's outcome carries its own run's trace as `:nested`, and
where `passes` makes what an edge hands on, `:own` is the step's own
value. `:value` is the value there, left out where the trace keeps none:
the `:digest` option of `writ.run/run` maps each value kept (to a hash
or an id, say) and the meta then says `:digested true`; `:digest :none`
keeps none. A step that throws, or a run past `:depth`, is recorded
with `:error` in its meta and no `:end`.

`:vars` names the state variables a trace's states carry, each a key
of the state (a symbol, so it never meets a field), as ITF keeps them:
`writ.run` names a spec's `vars` there and puts their values on each
step's states, `{:kind :step :step take-cash :value .. cash 100 sales 0}`.
`:loop i` makes the trace a lasso: the states from index `i` on repeat
forever. `:meta` says what the trace is of: `:source` (`:writ.run`,
`:walk`, `:graph`), `:kind` (`:run`, `:counterexample`, `:path`,
`:lasso`), `:target` or `:spec`, `:law`, `:pattern`, `:in`, `:end`,
`:error`, `:digested`, `:depth` and `:cut-off`.

`writ.trace/problems` says what is wrong with a value as a trace,
`writ.trace/read-traces` reads them from EDN text and refuses one that
is not, and `writ.trace/show` reads one as a report prints it:
`reserve :held -> pay :paid -> :booked`, steps at once as
`[a :ok | b :ok]`, a lasso's loop after `then forever:`. A recorded file
may still hold runs in the shape `writ.run` wrote before the format,
`{:run target :in x :trace [{:step s :v x} ...] :end [o v]}`; they are
read as they were.

### Which code does a step

A step is the target's fn of its name. Where the code calls it something
else, or does it in several fns, `step` says so:

```clojure
(step hold reserve)
(step charge [price settle])   ; charge is (settle (price s))
```

Each name is a fn of the target, or of another namespace through the
spec's aliases; each fn is given the one before's result. The step is
then read and checked as a fn step: its outcomes are read from the code
of `(settle (price s))`, a driver's call `(settle (price held))` is read
as a call of `charge`, and every law of the step runs that call, so it
is tested and proved over the real fns (`ticket-counter-spec`). The fns a
step maps to need no `ann`. A step the target defines a fn for cannot be
mapped.

Code with no fn per step, one fn that moves the program's state, names
that fn with the header's `:step`, and a step may then be a state, a
predicate of it:

```clojure
(spec app.gate
  {:in   {:phase Start, :coins Nat, :pushes Nat}
   :out  {:done Any}
   :step turn})

(graph
  locked   {:coin unlocked, :empty :done}
  unlocked {:push locked})

(step locked (fn [s] (= :locked (:phase s))))
(step unlocked (fn [s] (= :unlocked (:phase s))))
```

The step is `turn` on a value in its state, and its outcomes are the
states it lands in: an edge to a step that is a state is taken when the
result is in that state, and the one edge to `:out` when it is in none
of the graph's states (several edges to `:out` take `outcomes`). So the
step's laws are the design's refinement check: `gate:locked`, every move
of `turn` from a locked gate is an edge the graph has; `gate:locked:coin`,
each edge is one `turn` makes; `#cases`, no result is in two states; and
`gate:locked:at`, what reaches the step is in its state. A run round
the loop composes from the loop's root, as for any step (`gate-run-spec`).
`plan` shows each step as its state and the fn that steps it.

### Cutting a graph in two

`(spec/split 'my.spec)` proposes where a graph that has grown can be
cut: each part that one step dominates (every run into it passes that
step first) can be a nested spec, its outcomes the edges that leave the
part, and the outer graph names it as one step. Each proposal has the
nested spec's text, with the `:in` writ infers for what reaches the
entry, the outer graph's new rows, the step laws, outcomes and patterns
that name a moved step, and what is left to do: moving the steps' code
into the nested spec's namespace, and calling its entry where the code
called the step. `split` writes nothing. A part with a fork or a join in
it is not proposed.

### Still to come

What the design in
`docs/superpowers/specs/2026-12-10-behaviour-graph-dsl.md` leaves for
later: a measure for `leads-to` over a loop, and a `split` that moves
the code as well as the spec. A spec without `:in` or `:out` has a graph
whose states are types or values (see [The state graph](#the-state-graph)).

## An example

A fn whose meaning is a property of its result, a sort say, is
specified with an `ann` and laws. The implementation:

```clojure
(ns my.sort)

(defn insert [x xs]
  (if (seq xs)
    (if (<= x (first xs))
      (cons x xs)
      (cons (first xs) (insert x (rest xs))))
    (list x)))

(defn isort [xs]
  (if (seq xs)
    (insert (first xs) (isort (rest xs)))
    ()))
```

The spec:

```clojure
(ns my.sort-spec
  (:require [writ.spec :refer [spec ann law graph refine]]))

(spec my.sort {:require :proved})

(ann insert [Nat (List Nat) -> (List Nat)])
(ann isort  [Unsorted -> Sorted])

;; insert works on any list, and keeps a sorted one sorted: that is a step
(ann insert [Nat Sorted -> Sorted])

(defn ascending? [xs]
  (or (empty? xs) (apply <= xs)))

;; the problem's states: a list goes in, a sorted list comes out
(refine Unsorted (List Nat))
(refine Sorted [xs (List Nat)] (ascending? xs))

(graph {:name sorting})

(defn occurrences [x xs]
  (count (filter #(= x %) xs)))

;; the anns already say a sort puts its input in order; it also
;; keeps every element, duplicates included
(law permutation (forall [x Nat, xs (List Nat)]
                   (= (occurrences x (isort xs)) (occurrences x xs))))

;; and insert adds exactly one x
(law insert-adds (forall [x Nat, xs (List Nat)]
                   (= (occurrences x (insert x xs)) (inc (occurrences x xs)))))
```

The check runs with the rest of the tests. `(spec my.sort)` also defines
`writ-check`, a clojure.test test in the spec namespace that runs
`(spec/check 'my.sort-spec)` and fails with the report's message, so
`(clojure.test/run-tests 'my.sort-spec)`, or any runner that loads the
namespace, checks the spec. A runner that finds test namespaces by name
has to be told about the `-spec` ones: with Cognitect's test-runner that
is `-r ".*-(test|spec)$"`, with Kaocha `:ns-patterns ["-test$" "-spec$"]`.

`{:test {:seed 42 :trials 200}}` passes options to that check, and
`{:test false}` leaves the test out, for a spec that is meant to fail or
one a test checks by hand:

```clojure
(ns my.sort-test
  (:require [clojure.test :refer [deftest is]]
            [writ.spec :as spec]))

(deftest sort-meets-its-spec-as-tested
  (let [r (spec/check 'my.sort-spec {:require :tested})]
    (is (:ok r) (:message r))))
```

An ann from one declared type into another is a step of the spec's
state graph (the older form of a graph, see [The state
graph](#the-state-graph)), and each step is a law: `sorting:unsorted:isort` says every
list `isort` returns is `Sorted`, and `sorting:sorted:insert` that
`insert` keeps a sorted list sorted. Each step the graph names must also be taken,
by some input. If `insert` dropped a value equal to the head, the report
would read:

```
writ.spec: my.sort-spec against my.sort: FAILED

law `permutation` fails for
  x  = 9
  xs = [9 9]
  (occurrences x (isort xs)) => 1
  (occurrences x xs) => 2
  (shrunk from {x 9, xs [0 6 13 8 10 19 9 4 11 9 4 5 9 9 13 2 18]}, failing on test 20)
  (replay with {:seed 42})
```

A static failure stops the check before any law runs:

```
Writ: recursive call to `isort` does not descend: no argument is a
structurally smaller part of its own parameter (destructure it, or use
dec/rest/next of it under a test)
```

## Before the code

A spec is written first, so it is checked first. When its target has no
source yet, `check` checks the spec alone and says so: `no
implementation yet`, never `:ok`. Each type the spec names is drawn and
must conform (a refinement that starves, or a `{:build f}` that builds
values outside it, shows here); each example must fit its fn's signature
and `:requires`; each graph must be wired by the signatures; a behaviour
graph must pass the checks that need no code (its targets, every outcome
in `:out` reached, every step reached and able to finish, no spec
containing itself, its `outcomes`); each law must call the target. And each law that calls a fn on its own variables
is run at that fn's examples, the unwritten fns answering there and
nowhere else, so a law and an example that disagree are found before
anyone writes code to satisfy both:

```
writ.spec: shop.core-spec against shop.core: no implementation yet
  the spec alone: 2 types make values that fit them, 1 examples read, 1 laws run at the examples' arguments

law `the-price` contradicts the example (price 2) => 7
    (price q) => 7
    (* 3 q) => 6
    at {q 2}
```

## What a spec should say

Start from the problem, not the code. Ask what makes an answer right, and
write that down in the problem's own terms.

- **Characterise the result.** A sort's output is ordered and is a
  permutation of its input. Together those two laws are the whole meaning
  of sorting, and nothing else satisfies both.
- **Compare with a model.** When there is an obvious reference, say the
  code agrees with it: a search tree built from `xs` lists
  `(sort (distinct xs))`. The model can be slow or naive, because it only
  runs in the check.
- **Relate operations.** Say what the pieces do together: decoding an
  encoded value gives the value back, `insert` adds exactly one element,
  `pop` undoes `push`.
- **Keep invariants.** Say what every operation preserves: an ordered list
  stays ordered, a balanced tree stays balanced.
- **Use the spec's own vocabulary.** Measure results with helpers defined
  in the spec (`ascending?`, `occurrences`), never with the
  implementation's fns. A law that checks the code with the code is
  circular: if both are wrong in the same way, it still passes.

What a spec should not be:

- A list of examples. A law with no quantifier is fine as an anchor, but
  on its own it is only a test.
- A restatement of the types. `ann` already covers those.
- A restatement of the code, or a law that is true of anything. writ
  rejects these as vacuous.

writ enforces the last two points in the check:

- **Vacuous laws fail.** A law that calls no function of the target, or
  that `writ.norm` proves without looking at the implementation, holds for
  any code, so it says nothing about this code. Examples are
  `(= (isort xs) (isort xs))` and `(= (+ n 0) n)`.
- **Gaps fail.** Once every law holds, writ swaps each signed public
  function for well-typed stand-ins: a constant, an argument passed
  through, and the real result perturbed (reversed, missing its first
  element, one more, or another value of the return type). If some
  stand-in still satisfies every law, the spec does not pin that function
  down, and the report says which stand-in got through:

```
the spec does not pin down `isort`: every law still holds when it always returns ()
  or when it returns the real result without its first element
  State what `isort` must do, so that a law rejects this.
```

That report is what a spec with only the `sorted` law produces. Adding
`permutation` closes both gaps.

One more stand-in catches a spec made only of anchors. When every law
calls a function with the same argument fixed to literals, the laws say
what it does at those values and nothing else. The stand-in agrees with
the real function there and returns something different everywhere else.
For a classifier whose laws only mention the sentinels `-127`, `-2`, `-1`
and `0`, the report reads:

```
the spec does not pin down `classify-read`: every law still holds when it returns a different value whenever `n` is not one of -127, -2, -1, 0
  State what `classify-read` must do, so that a law rejects this.
```

The stand-ins are a fixed family, so a spec that rejects them all can still
be too weak. `{:adequacy :mutants}` adds mutants of each fn's own source:
the fn with one operator swapped (`<` for `<=`, `inc` for `dec`, ...), an
integer one off, or an if's branches swapped. A mutant must pass writ's
static check, so it is well-typed and terminates, and it counts only when
some input tells it apart from the real fn; one that no input tells apart
is the same fn, and never a gap. For `sign`, whose laws say what it does
at positive and negative `n` but not at 0:

```
the spec does not pin down `sign`: every law still holds when it has 1 for 0 in (cond (pos? n) 1 (neg? n) -1 :else 0), and it differs from the real fn on {n 0}
```

A mutant the samples do not tell apart is run again at the input that
shows it: each law that calls the fn on its own variables is run with
them set to that input. If one fails there, the mutant is rejected, and
the miss was the data's. A survivor is then a gap in the laws, and the
report says so: `and no law tells it apart, even run there`. writ seeds
the numbers in the code, the large ones too, so a threshold of 5000 is
tried at 4999, 5000 and 5001.

A spec may give examples beside its laws: `(example price [6000] 12000)`
says `(price 6000)` is 12000. It is checked as a law, `example:price:1`.
It also asks the other laws to pin `price` down there: a stand-in that
agrees with `price` everywhere but at 6000 must break one of them, or the
report says no law but the example says what `price` returns there. An
example is checked against the laws, not the laws against code written
by the same hand.

The stand-ins that change the real result change it the ways a mistake
keeps its type: a number one more or one less, a collection without its
first or last element or with one added, a record with one field changed.

Each law of the spec's own is also judged alone: one that tells none of
the stand-ins of the fns it calls from the real ones, such as a law that
says only `(every? nat-int? (isort xs))`, is named in the report. On its
own it holds of a constant answer too.

Passing this check is necessary for a good spec, not sufficient.

## Writing a spec

A spec namespace requires `writ.spec` and uses these forms.

- `(spec target.ns)` names the namespace it constrains. It comes first.
  In a namespace named for its target, `my.sort-spec`, `(spec)` or
  `(spec {:require :proved})` is enough: the target is `my.sort`.
- `(spec my.app "doc" {:in {...} :out {...}})` makes a behaviour spec,
  whose `(graph step {outcome next} ...)` maps each step's outcomes to
  the next step or to one of the spec's outcomes, and `(outcomes step
  {outcome pred})` says which outcome a plain result is. See
  [Behaviour specs](#behaviour-specs).
- `(ann f [A B -> R])` gives fn `f` its parameter and return types. Every
  public fn needs one: a public fn with no `ann` fails the check, since
  nothing would check it. Sign it if the plan has it, or make it private
  with `defn-` if it is a helper. A private helper that recurses over a
  collection needs an `ann` too, because writ has to know the collection
  is finite to accept the recursion.
- `(ann f [A -> R] {:requires (fn [a] ...) :ensures (fn [a r] ...)})`
  says more than the types: what the arguments must meet, and what the
  result meets given them. See [Signatures that say more](#signatures-that-say-more).
- `(refine Name [x Base] pred)` is a type: the values of `Base` where
  `pred` holds. See [Refinements](#refinements).
- An `ann` from one declared type into another, `(ann close [Open ->
  Closed])`, is a step of the spec's state graph, and a fn has an ann for
  each state it steps from; `(Or A B)` is a result in either.
  `(graph {...})` gives the graph's rules, its start and final states,
  `(never A B)` and `(before A B)` its paths, and `(at A pred)` what
  holds of a state. See [The state graph](#the-state-graph).
- `(data Name Ctor (Ctor2 FieldType ...) ...)` declares a datatype the
  target's values use. `(data Box [a] (Wrap a))` takes type parameters.
- `(law name proposition)` states a law.
- `(lawful f :order)`, `(inverse decode encode)` state the whole contract
  of a kind of operation in one form. See [Law families](#law-families).
- `(fails f :Tag (fn [a b] ...))` says exactly when `f` returns a failure.
  See [Declared failures](#declared-failures).
- `(rejects f (fn [...] ...))` names a wrong implementation the laws must
  tell apart. See [Rejected implementations](#rejected-implementations).
- `(brand Cents Nat)` is a type no other brand stands in for. See
  [Brands](#brands).
- `(calls f [g ...])` states exactly which fns `f` calls, and
  `(calls f {:through [g] :not [h]})` what it reaches. See
  [The call graph](#the-call-graph).
- `(calls f [param ...] [link link ...] ...)` states the path data takes
  through `f`. See [Data paths](#data-paths).
- `(graph {:step f} state {event state} ...)` states that a fn steps a
  state machine by a transition table. See [Graphs of values](#graphs-of-values).
- `(assume ns/f [A -> R])` and `(assume name proposition)` state what the
  spec takes as given about code writ does not check. See
  [Assumptions](#assumptions).

A spec may define its own helper fns, like `ascending?` above. They run
only when laws run. A helper may not share a name with a public fn of the
target: a law's free name is read as the target's fn first, so the helper
would silently be replaced by the code it is meant to judge. writ rejects
the spec instead, and says which name to rename.

### Types

Built in: `Nat Int Bool String Char Keyword Symbol Float Double Unit Any`,
`(List T)`, `(Vec T)`, `(Set T)`, `(Map K V)`, `(Tuple T ...)`, `(Opt T)`
(a `T` or nil), records (see [Records](#records)), `(Index :key Record)`
(see [Collections of records](#collections-of-records)), and function types
`(-> A B R)`, of up to eight arguments. Declared types come from `data`.

A keyword, string, integer or boolean is a type of that one value, and
`(Or A B ...)` is a value of any one of its types, so a choice of
keywords needs no predicate:

```clojure
(refine Status (Or :open :overdrawn))
(refine Open [a {:status :open, :fee Nat}] (zero? (:fee a)))
(ann status [Int -> Status])
```

A literal type generates its value and holds only it. The static check
gives each keyword in the code its own type, so a misspelled one fails
before any law runs: `status` returning `:opne` is rejected with
"`:opne` is not one of (Or :open :overdrawn)", and `(assoc a :status
:clsoed)` where the result's `:status` is `:closed` is rejected too. A
keyword the code computes is a `Keyword`, which may be any of them.

`Float`, `Double` and `Any` hold no NaN; `Float!`, `Double!` and `Any!`
are the same with NaN among their values, and their generators produce
it, alone and inside vectors. Clojure's `=` says NaN is not NaN, so a law
that compares values of a `!` type with `=` is false at a NaN, and writ
says so when it finds one. `writ.spec/same` is `=` with NaN the same as
NaN, at any depth: compare with it where you mean the same value.

```clojure
(law a-binder-captures-any-value
  (forall [s Symbol, v Any!] (same (capture [:Bind s] v) {s v})))
```

`(List T)` means any seq: a list, a vector, a lazy seq or nil. Generated
inputs mix all four, so code that only works on one of them fails. `conj`,
for example, prepends to a list and appends to a vector.

A generated `String` is most often letters and digits, and now and then
any printable ASCII with tabs and newlines, so code that trims or splits
meets whitespace. A generated `Int` stays between `-max-size` and `max-size`, so -50 to 50
by default, and a `Nat` between 0 and `max-size`. A law quantified over
`Int` therefore never reaches a value like `-127`. When specific values
matter, such as a return code's sentinels, anchor each one with a law that
names it: `(law eof-sentinel (forall [e Bool] (= :eof (classify-read -127 e))))`.

A collection is at most `max-size` long, and one inside another collection
at most its square root, 7 by default, so a map of vectors stays near the
size rather than its square; the numbers inside it still range over the
whole size, and a collection of a type with few values, such as a queue of
one of four members, keeps the whole size. A map or index whose key can
take only a few values (a `Bool`, an integer refinement such as `(< t 3)`,
a data type of constants) draws its keys first and makes a value for each
distinct one, so it is as full as when every entry was drawn, without
making the values that would share a key.

### Data

A data value is a vector headed by its constructor keyword: `[:Leaf]`,
`[:Node l v r]`. The code builds one as a vector literal and takes it apart
with `case` on its tag:

```clojure
(defn size [t]
  (case (first t)
    :Leaf 0
    :Node (let [[_ l _ r] t] (+ 1 (size l) (size r)))))
```

writ checks this statically:

- The `case` names only constructors of the type, and covers every one
  unless it has a default. That holds for a value destructured from a
  typed `Tuple` too: with a game typed `(Tuple Phase Ball)`,
  `(let [[phase ball] game] (case (first phase) ...))` must cover every
  `Phase`.
- No arm is dead. A default beside an arm for every constructor is never
  taken, and fails. Where a fn's anns step from constructor states alone,
  as `(ann go [Red -> Green])`, an arm for a constructor no ann lets in is
  never taken either, and fails when a default would take its place.
- A clause destructures only the fields of its own constructor.
- A literal `[:Node ...]` has exactly the fields `Node` declares, and each
  field whose type is known fits. A type parameter takes its type from the
  first field that is exactly that parameter, and must agree after that.
- The value is read only through that `case`. `first`, `second` or `nth`
  anywhere else is rejected.

#### Multimethods

A multimethod whose methods are all in its namespace is read as one fn
that dispatches with `case`, each method a branch:

```clojure
(defmulti area first)
(defmethod area :square [[_ side]] (* side side))
(defmethod area :rect [[_ w h]] (* w h))
```

is checked as `(defn area [arg0] (case (first arg0) :square ... :rect ...))`,
and signed like any fn, `(ann area [Shape -> Nat])`. So the data rules
above hold for it: a method for each constructor, or a `:default` method.
A missing one is found before anything runs, where Clojure would throw on
the first call:

```
`area`: the `case` on `arg0` (Shape) does not handle :rect; add a `defmethod area :rect`, or a :default method
```

A method that calls the multimethod is a recursive call, checked for
descent, and the prover unfolds the multimethod as any fn, by induction
too. Dispatch values must be literals (keywords, strings, numbers,
booleans, nil, characters and vectors of them), for which dispatch is
`=`. A class as a dispatch value, a `:hierarchy`, methods of different
arities and variadic methods are refused. Methods added from another
namespace are not seen.

### Collections of records

A problem with many entities keeps them together, and its rules are about
all of them at once: no two members share an email. `(Index :id Member)`
is a map of `Member`s, each kept under its own `:id`, and `:unique
[:email]` says no two share an email (two with no email, nil, share
one):

```clojure
(refine Member [m {:id Nat, :email String}] true)
(refine Db [db (Index :id Member :unique [:email])] true)

(ann register [Db Member -> Db])

(graph {:name registry :start [Db {}] :final [Db]})
```

Generated values are built that way, keyed and with no field shared, not
filtered for it. A refinement of an Index is built the same way: a record
is kept only when the index with it still meets the refinement's
predicate, so a rule across the records, no two bookings of a room at
once, costs nothing to generate. The refinement checks the key and
unique fields in its predicate too, so the step law `registry:db:register` says a registration
lands in a `Db`: keyed by id, no email twice. A `register` that forgets
to look at the emails fails it:

```
law `registry:db:register` fails for
  db     = {1 {:email "", :id 1}}
  member = {:email "", :id 0}
  a register from db must land in db
```

A rule across the records that the type cannot say goes in an invariant
or the refinement's predicate; `writ.spec/unique-by?` says no two of a
collection share a value of a fn. Such a rule is usually kept by
induction, and each edge may assume the invariants of the state it
leaves; see the invariants under [The state graph](#the-state-graph).

### Records

Most Clojure code keeps its entities in maps. A map literal of keyword keys
is a record type, each key with the type of its value:

```clojure
(refine Member [m {:id Nat, :email String, :points Nat, :nick (Opt String)}] true)
(refine Fresh  [m Member] (zero? (:points m)))

(ann join  [Nat String -> Member])
(ann award [Member Nat -> Member])

(law award-touches-only-points
  (forall [m Member, n Nat] (= (dissoc (award m n) :points) (dissoc m :points))))
```

A value of the record is a map with every key whose type is not `(Opt T)`,
each holding a value of its type. An `(Opt T)` key may be absent or nil.
The map is open: keys the record does not name may be there too, though
generated values carry only the named ones, an `(Opt T)` key now absent,
now nil, now set. `refine` names a record, as `Member` above, and carves
states out of it, as `Fresh`.

The code builds records as map literals and reads them with `(:k m)`,
`get`, `assoc`, `dissoc` and `{:keys [...]}` destructuring. The static
check follows the keys:

- A literal map where a record is expected must carry every required key,
  each value fitting its type:

  ```
  `join` returns {:email String, :id Nat, :nick (Opt String), :points Nat} but its body has type {:email String, :id Nat}: the body leaves out :points
  ```
- Reading a key the record does not name fails. The map may hold it, but
  far more often the name is misspelt:

  ```
  `award`: `m` is a record with keys :email, :id, :nick, :points, and has no key :point. Read one of its keys, or add :point to its type, as (Opt T) if it may be absent
  ```
- An `(Opt T)` key read is `(Opt T)`, not `T`, so returning it where a
  `T` is due fails with "it may be nil". A default does not change that:
  `(:nick m "")` is nil when `:nick` is there and nil. Write
  `(or (:nick m) "")`.
- `assoc` and `dissoc` on literal keys give the record with that key set
  or gone, so dissoc'ing a required key and returning the map fails too.

The prover reads `get`, `assoc`, `dissoc` and `contains?` on literal keys,
knows a record's key holds its type (so `(:points m)` is a `Nat`), and
takes a map destructure of a record as the record itself. The member laws
above are proved by rewriting. Symbolic evaluation runs on records too,
so a step over a record state is proved never to throw, and the solver
finds a record no test generates, such as a member with more points than
any generated one. A record's value may hold keys the record does not
name, so a law that counts or lists all of its keys, or compares it with
a map built afresh, is never proved, only tested.

#### defrecord

A `defrecord` of fields is a record type too. `record-type` gives its fields
their types, in the defrecord's field order:

```clojure
;; the code
(defrecord Point [x y])
(defn shift [p dx] (assoc p :x (+ (:x p) dx)))

;; the spec
(record-type Point [x Int, y Int])
(ann shift [Point Int -> Point])
```

`Point` is then the record type `{:x Int, :y Int}` whose values are Point
records: they are built with the code's own `map->Point`, and a fn signed
to return a `Point` must return one. A map with the same keys is not a
Point; Clojure never finds the two equal, so a `shift` that builds
`{:x .. :y ..}` afresh fails its signature where it returns. `->Point` and
`map->Point` are signed from the fields, and no law is asked of them.

The static check reads the defrecord as those two fns. The prover reads a
`Point` as its fields but does not unfold the constructors: a law about
`(:x (shift p d))` is proved, one about what `->Point` builds is tested.
A defrecord with methods or protocols is refused, as is the record's
class used by name, `(Point. 1 2)`, and a field read through interop,
`(.x p)`.

### Laws

A proposition is built from:

- `(= a b)`
- `(and P ...)`
- `(=> P Q)`, where cases in which `P` does not hold are skipped; inside an
  expression, `(every? (fn [k] (=> P Q)) ks)`, it is a value, true where `P`
  does not hold
- `(forall [x T, y U] P)`
  A binder may go without its type when the law passes it straight to a
  signed fn: in `(forall [k xs] (= (* k (total xs)) (total (scale k xs))))`
  `k` and `xs` take the types `scale`'s `ann` gives those slots. A binder
  that fills slots of two types, or none, needs its type; the check says
  which. A type is a list, a map or a capitalised symbol, so a binder name
  is not capitalised.
- `(exists [x T] P)`
- `(throws? e)`, true when evaluating `e` throws (lazy seqs in what it
  returns are realised first). Refer it from `writ.spec` with the rest. An error writ raises, an argument or result that
  breaks a signature, is not counted: it is rethrown, and the law fails
  with it, since the law misuses the code rather than finding it throws.
- any other expression, which holds when it is truthy

A hypothesis no generated input meets, such as `(= a (* 3 (+ b 40)))` when
a generated `Int` stays within 50 of 0, tests nothing. writ then asks the
solver for inputs that meet it: where the law is false there, the report
gives the solver's counterexample, confirmed by running the code; where
the law is proved, the proof stands on up to three inputs the solver found
for the hypothesis, and the stand-ins are judged at them too. Only when
the solver finds none either does the law fail with "the hypothesis never
held".

A set of integers made by `range` is read as an interval: its members,
its count, whether it is empty, and its intersection with another range
come from its bounds, so a law like "two spans overlap when their unit
sets meet", `(seq (set/intersection (set (range s1 e1)) (set (range s2
e2))))`, is proved or refuted by the solver. A spec's alias of
`clojure.set` is read as `clojure.set`.

An `exists` over a `Nat` or `Int` whose body is bounds on it, with the
spec's own one-expression helpers read through, means the bounds meet:
`(exists [t Nat] (and (<= s1 t) (< t e1) (<= s2 t) (< t e2)))` holds
exactly when each lower bound is below each upper one: `(<= (+ s1 1) e1)`,
`(<= (+ s1 1) e2)`, `(<= (+ s2 1) e1)`, `(<= (+ s2 1) e2)`. writ reads it
that way, so a law of that shape is proved or refuted by the
solver, where a nested `exists` of any other shape is only sampled:

```clojure
(defn holds? [s t] (and (<= (:start s) t) (< t (:end s))))

(law overlap-means-a-shared-unit
  (forall [a Span, b Span]
    (=> (overlaps? a b) (exists [t Nat] (and (holds? a t) (holds? b t))))))
```

```clojure
(law reading-past-the-end-throws
  (forall [v (Vec Nat), i Nat] (= (throws? (at v i)) (>= i (count v)))))
```

A `forall` may range over fns: a variable of type `(-> Nat Bool)` is a
pure fn, each one answering the same arguments the same way, drawn at
random like any value. A law over them says what the code does with any
fn it is given:

```clojure
(law what-is-kept-passes
  (forall [p (-> Nat Bool), xs (List Nat)] (every? p (keep-where p xs))))
```

A generated fn in a counterexample prints as the calls it answered, `p =
(fn {0 true, 3 false})`.

Inside a law, a free name refers first to the target's public fns, then to
the spec's own helpers, then to the target's private fns and values, then
to `clojure.core`. A spec need not make anything public to say what it
does: `(law (forall [x Int] (<= (clamp x) limit)))` may call a `defn-` and
read a `def ^:private` of the target, and so may every law writ makes for
it (an ann's `:requires` and `:ensures`, the state graph's steps, a
behaviour graph's steps and routes, `fails`, `example`, termination). A
private name the spec's namespace already resolves, a helper of its own
or a `clojure.core` fn the target shadows, stays the spec's. The law is
reported as written; it runs through the var, `@#'target/clamp`.

### The call graph

Laws say what the code computes. They can't say how the code is put
together, and an implementation can compute the right thing through the
wrong structure: it inlines a helper instead of calling it, so the two
drift apart the next time the helper changes, or it skips a layer and
checks validity itself instead of going through the fn that owns the
rule. Every law still holds. `calls` states the structure:

```clojure
(ns my.pipeline-spec
  (:require [clojure.string :as str]
            [writ.spec :refer [spec ann law calls]]))

(spec my.pipeline)

(calls normalize [str/lower-case str/trim])
(calls respond   [valid?])
(calls handle    [normalize respond])   ; not valid?: respond owns that
```

`(calls f [g ...])` means `f`'s direct calls are exactly that set, no
more and no fewer. A plan often knows the layers but not every helper, so
the map form states reach instead:

```clojure
(calls handle {:through [normalize respond] :not [str/upper-case]})
```

`:through` names fns `handle` must reach, directly or through any chain
of the namespace's own fns; `:not` names fns it must never reach. A
reach that breaks the rule is reported with its path:

```
the call graph of `handle` is not the one the spec gives
  `handle` reaches `clojure.string/upper-case`, which the spec says it never does: handle -> normalize -> clojure.string/upper-case
```

The call graph is read from `f`'s source:

- A simple name is one of the target's own fns. A qualified name is a fn
  of another namespace, resolved through the spec's aliases, so
  `str/trim` is `clojure.string/trim`.
- A fn counts when it is called or referred to as a value, as in
  `(map normalize xs)`.
- `clojure.core`, host members and `f` calling itself are left out.
  Recursion is the termination rule's business.
- A local binding that shadows a fn is not a call to it. The body is
  lowered and its locals renamed apart before the graph is read.

A `calls` failure is reported beside the laws, and it fails the check:

```
the call graph of `handle` is not the one the spec gives
  `handle` does not call `respond`, which the spec says it calls
  `handle` calls `valid?`, which the spec does not list
  the spec says `handle` calls exactly normalize, respond. Call through the layers the spec names instead of around them.
```

A passing report lists each fn's call set.

`calls` also guards the line between pure code and effects. The static
check lets calls into other namespaces through unchecked, so