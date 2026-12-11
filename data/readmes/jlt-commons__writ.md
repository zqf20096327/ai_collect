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

The older forms, a state graph of `ann` steps with `graph` rules,
`machine` and `flow`, still work and are documented below, but are to be
replaced by behaviour specs; a migration doc is coming.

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

The spec does not shape the code. There is no framework and no executor
to call: the steps are ordinary fns, and the code routes between them
however it likes, with a driver fn, with steps that call each other, or
with a loop over events. writ reads each step's outcomes and the routing
from the code's source, and checks both against the graph.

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
  Every outcome in `:out` must be reached by some edge. The shapes are
  not checked yet.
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
   :out {:enrolled {:email String} :refused {:reason Keyword}}})

(graph
  writ.spec-demo.onboarding {:done seat, :error :refused}
  seat                      {:seated :enrolled, :full :refused})
```

The outer spec checks only its own steps; the nested spec is checked in
its own namespace. A spec may not contain itself, directly or through
others.

### Routing

writ finds where the code routes the graph, in one of three places:

- **A driver**: the fn `:entry` names, else a fn named `run`, `handle` or
  for the target's last name that calls a step.
- **The steps**: no driver, and the steps call each other; a step's call
  of another is a transition, and a tagged return ends the step.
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
- the driver passes each step the outcome value of the step before it
  (the result itself, for a step read by predicates), and returns
  `[outcome value]`, an outcome in `:out` with a step's outcome value,
  else a static error such as `` `sell` passes ... to `pay`, not the
  outcome value of ... `` or `` `sell` returns ..., which is tagged with
  no outcome in :out ``;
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

**Walked runs.** A step that composed paths can't reach is checked by
walking the graph instead: runs from `:in` through the real fns, each at
most `:depth` steps. That happens when a loop that changes the value it
passes round leads to the step (the first step too, when such a loop
comes back to it), when a nested spec leads to it, when more than 16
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
law `spiral:circle` is inconclusive: the run from {:n -1} took 50 steps without reaching an outcome in :out, at step `circle` (raise :depth or check for a loop)
  A run that does not finish neither passes nor fails a law.
```

### Reading the report

The check stops at the static checks first: the graph's own (targets,
soundness, nesting), then the outcomes of the steps' code, then the
routing. Each error names the step or the fn, and the code path. No law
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
  holds. Law: `signup:validate-session:authorized:when`.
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
argument it passes on. On a nested spec, `ensures` is checked against
that spec's interface alone, over every value of its `:in` and of the
outcome's `:out` shape: if the interface does not promise it, the
outer spec cannot rely on it. `at` on a nested spec is checked over
what reaches it in the outer graph. A guard or frame on a nested spec
belongs in that spec, and is refused here.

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
left to the laws), and the laws it gets, each with what it says and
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

`(all a b)`, `(any a b)` and `(join a b)`, steps that run at once and the
step that waits for them, are part of the form but refused for now:

```
`graph`: `(all fetch-user fetch-orders)` runs steps at once; all, any and join are not supported yet
```

### Still to come

The rest of the design in
`docs/superpowers/specs/2026-12-10-behaviour-graph-dsl.md`: properties over whole runs, the
shapes `:out` gives, the data chain between steps, an executor and run
traces, steps that run at once, and the move of the older `graph`, `machine` and `flow` forms onto
this one, with a migration doc. A spec without `:in` or `:out` keeps the
older forms.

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

(graph sorting {})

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
  `(graph name {...})` gives the graph's rules: its start, final states,
  and what may never happen. See [The state graph](#the-state-graph), an
  older form, to be replaced by behaviour specs.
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
- `(flow f [param ...] [link link ...] ...)` states the path data takes
  through `f`. See [Flows](#flows), an older form, to be replaced by
  behaviour specs.
- `(machine name {...})` states that a fn steps a state machine by a
  transition table. See [Machines](#machines), an older form, to be
  replaced by behaviour specs.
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

(graph registry
  {:start [Db {}]
   :final [Db]})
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
check lets calls into other namespaces through unchecked, so a pure core
that writes to a storage namespace passes it, and passes every law that
doesn't look at the store. Its call set names the stray call:
`` `shorten` calls `shortener.store/remember!`, which the spec does not
list``. [examples/](examples/README.md#shortener) has this case, run
against a real server.

`f` may be a fn of another namespace, named through the spec's aliases.
That is how a spec reaches the effect shell, which writ doesn't check but
which is where the core gets called: `(calls server/app {:through
[core/handle]})` fails if the shell answers requests some other way. In
such a form, a simple name is a fn of that namespace.

`(spec/call-graph 'my.ns)` returns the graph of any namespace as
`{f #{g ...}}`. It reads the source without loading or checking it, so it
works on effect code too, and it's the quickest way to write a first
`calls` form. `(spec/mermaid 'my.ns)` renders the same graph as a mermaid
flowchart. Given a spec namespace, `(spec/mermaid 'my.spec)` draws the
target's graph with the spec laid over it. A call the spec doesn't list
is a dotted edge marked `not in spec`, and a listed call the code doesn't
make is an edge marked `missing`:

```
flowchart LR
  handle["handle"]
  normalize["normalize"]
  respond["respond"]
  valid_Q["valid?"]
  handle --> normalize
  handle -.->|not in spec| valid_Q
  respond --> valid_Q
  handle --x|missing| respond
```

writ also uses the call graph in its static rules, whether or not the
spec has `calls` forms:

- A definition refers only to definitions above it, or to a name a
  `(declare g)` above it introduces. So the graph's only cycles are
  self-recursion and fns that call each other through a `declare`. A
  declared name must be defined later in the namespace. A defn and the
  local fns it binds can't be mutually recursive.
- `scan` walks the graph: a fn that calls one writ can't check is reported
  with "it uses `f`, which writ cannot check", so one effect deep in a
  call chain shows up at every caller above it.

### Effect sets

writ checks pure code. An effect shell around it is read, not checked,
but a spec can still pin what each of its fns does beyond computing a
result:

```clojure
(effects shell/serve #{:io})
(effects shell/record! #{:io :state})
(effects handle #{})
```

The effects are `:io` (`println`, `slurp`, `spit`, `clojure.java.io`,
`System/getenv`), `:state` (`swap!`, `reset!`, `alter-var-root`), `:time`
(`System/currentTimeMillis`, `Instant/now`, `Thread/sleep`), `:random`
(`rand`, `shuffle`, `UUID/randomUUID`) and `:host`, interop writ cannot
place. writ reads them from the fn's code and from everything it calls
across the project's namespaces, and the check fails where they differ
from the set, either way, naming how the fn reaches an effect it is not
allowed:

```
`my.shell/serve-counted` does :state, which its effects do not allow: serve-counted -> swap!
```

`(spec/effects-of 'my.shell/serve)` shows the inferred set. A record
keeps each set, so `attest` counts a pin dropped, or one that allows more
than it did, as a weaker spec.

### Shells run against fakes

A spec can run its shell, with each effect fn replaced by a fake that
logs its calls, and state what the run returned and called:

```clojure
(fake shell/reserve! (fn [sku qty] :reserved))
(fake shell/charge! (fn [card amount] :charged))

(shell-law reserves-then-charges-once
  (forall [sku String qty Nat price Nat card String]
    (let [r (run (shell/checkout sku qty price card))]
      (and (= [:Paid (* qty price)] (:result r))
           (= [[card (* qty price)]] (called r shell/charge!))
           (before? r shell/reserve! shell/charge!)))))
```

`run` gives `{:result r}` or `{:error msg}`, with `:calls`, every call of
a faked fn in order. `called` reads the arguments of one fn's calls, and
`before?` their order. A failing law shows its arguments and the calls
the run made. A shell law that would reach an effect no fake replaces,
anything but `:state`, fails without running, naming the fn to fake.

`faults` makes each named fn fail in turn, the others faked, and holds
the shell to the answer that failure must give:

```clojure
(faults each-failure-has-its-answer
  (forall [sku String qty Nat price Nat card String]
    (shell/checkout sku qty price card))
  {shell/charge! :PaymentDown
   shell/reserve! :OutOfStock})
```

A run that throws, or returns anything but a vector of that tag, fails
it, and so does a named fn the shell never calls:

```
fault `each-failure-has-its-answer`: with `my.shell/charge!` failing, (shell/checkout "" 0 0 "") threw; answer [:PaymentDown ...] instead
```

### Recorded calls

Real use reaches inputs no generator draws. `spec/record` runs code with
the target's signed fns logging their outermost calls to an EDN file:

```clojure
(spec/record 'my.wallet-spec "test/calls/withdraw.edn" #(run-the-app))
```

and a spec's `recorded` form holds it to every call in the file:

```clojure
(recorded "test/calls/withdraw.edn")
```

Each call must be of a signed fn, its arguments and result must fit the
ann and its contracts, its result must agree with the fn's `fails` forms,
and the code must still give the result it gave:

```
recorded (withdraw 100 30 false) returned [:Ok 80], but `withdraw` now returns [:Ok 70]
recorded (withdraw -5 1 false): Writ: `withdraw` argument 1 (bal) expects Nat, got -5
recorded (withdraw 5 1 true) returned [:Insufficient], but (fails withdraw :Frozen ...) holds of its arguments
```

A call the code now answers otherwise is either a regression or a change
to accept: take a new recording.

### Effects as values

A shell can hold almost no logic. The core asks for effects as data and
reads their replies: `start` gives a step, `[:Do request state]` or
`[:Done result]`, and `step` takes the state and the reply and gives the
next. Both are the target's own fns, signed and checked like any other:

```clojure
(defn start [sku qty card amount]
  [:Do [:Reserve sku qty] [:Reserving card amount]])

(defn step [st reply]
  (case (first st)
    :Reserving (if (= :ok reply)
                 [:Do [:Charge (second st) (nth st 2)] [:Charging (nth st 2)]]
                 [:Done [:OutOfStock]])
    :Charging (if (= :ok reply) [:Done [:Paid (second st)]] [:Done [:PaymentDown]])))
```

`drive` runs the core on replies a law supplies, and gives `{:result r
:requests [...]}`, so failure handling is stated as ordinary laws:

```clojure
(law a-failed-charge-answers-payment-down
  (forall [s String q Nat c String a Nat]
    (= [:PaymentDown]
       (:result (drive (start s q c a) step
                       (fn [req] (if (= :Charge (first req)) :down :ok)))))))
```

The shell is a loop that performs each request and feeds back the reply.
`runner` holds it to that: it must call start, step and its perform fn,
and do no effect but through perform:

```clojure
(runner shell/checkout! {:start start :step step :perform shell/perform!})
```

```
runner `my.shell/checkout!` does :io past `my.shell/perform!`: checkout! -> println; do it in the perform fn, as a request
```

### Signatures that say more

A type says what kind of value a fn returns, not how it relates to what
it was given. An `ann` can say that too:

```clojure
(ann take-upto [(List Nat) Nat -> (List Nat)]
  {:ensures (fn [xs n r] (<= (count r) n))})

(ann clamp [Int Int Int -> Int]
  {:requires (fn [lo hi x] (<= lo hi))
   :ensures  (fn [lo hi x r] (<= lo r hi))})
```

The fns take the signed fn's arguments, in its order, with the spec's
own names for them; `:ensures` takes the result last. Each `:ensures` is
the law `clamp:ensures`: on arguments of the parameter types that meet
`:requires`, the result meets it. It is tested, proved and cited like any
law, so it is a contract the prover can lean on in the laws after it.
While the laws run, a call whose arguments break `:requires` fails at the
call, whoever makes it, and a result that breaks `:ensures` fails where
it returns:

```
`clamp` requires (<= lo hi), but is called with [9 0 0]
```

### Law families

Some operations come with a contract that is always the same: a
comparator is reflexive, antisymmetric and transitive; a merge is
associative and has an identity; a decoder undoes its encoder. One form
states all of it, with the types taken from the fns' `ann`s:

```clojure
(lawful by-age :order)              ; a comparator
(lawful same-key? :equivalence)     ; reflexive, symmetric, transitive
(lawful merge-totals :semigroup)    ; associative
(lawful merge-totals :monoid)       ; and the empty value is its identity
(lawful plus :monoid {:identity 0 :commutative true})
(lawful normalize :idempotent)      ; (f (f x)) is (f x)
(lawful [get-name set-name] :lens)  ; get-put, put-get, put-put
(inverse decode encode)             ; (decode (encode x)) is x
(inverse decode encode {:both true}); and (encode (decode y)) is y
```

Each expands to ordinary laws, named `order:by-age:transitive`,
`inverse:decode:encode` and so on, that are tested, proved and reported
like any other. A monoid over a collection or a string takes the empty
one as its identity; over numbers, where it could be 0 or 1, it needs
`:identity`. The families are the ones Effect states for its
Equivalence, Order, Combiner and Optic modules and for a Schema's round
trip.

A family says what kind of operation a fn is, not which one: a comparator
that calls everything equal is still an order. So a family's laws are
not reported as weak on their own, but the fn still has to be pinned
down: say which order it is with a law of its own.

### Declared failures

A failure is a value the code returns: `[:Insufficient]`, `:not-found`,
`{:error :expired}`. `fails` says exactly when each comes back:

```clojure
(data Result (Ok Int) (Zero) (Insufficient))
(ann withdraw [Nat Nat -> Result])

(fails withdraw :Zero (fn [bal amt] (zero? amt)))
(fails withdraw :Insufficient (fn [bal amt] (< bal amt)))
```

Each is two laws. `withdraw:fails:Insufficient` is an iff: `withdraw`
returns `:Insufficient` when the condition holds and at no other input, so
a guard one off (`<=` for `<`) fails it either way round.
`withdraw:fails:Insufficient:reachable` asks for an input that gets it,
so a failure no input can produce is reported. When several conditions
hold, the failure declared first wins, and each later condition is read
with the earlier ones false: code that checks them in another order fails.

The tag is read from the return type: a constructor of a `data` type is
the head of the value, and must be one of the type's constructors; a
`Keyword` result is the tag itself; anything else is read as a keyword, a
vector's head or a map's `:error`.

Once a fn has a `fails`, its outcomes are its result type's constructors,
and the check runs it on drawn arguments to see which it returns. One
that no `fails`, no law calling the fn and no ann of it names fails the
check, with an input that returns it:

```
`withdraw` returns :Frozen for some inputs, (withdraw 1 0 true) among them,
and nothing in the spec says when.
```

### Rejected implementations

The stand-ins are generic. The person writing the spec often knows the
particular mistake an implementation is likely to make, and can name it:

```clojure
;; a sort that drops duplicates is not what was asked for
(rejects isort (fn [xs] (sort (distinct xs))))
```

The fn joins the stand-ins. When every law still holds with it in place
of `isort`, the check fails:

```
the spec does not pin down `isort`: every law still holds when it is the implementation the spec rejects, (fn [xs] (sort (distinct xs)))
```

It is evaluated in the spec namespace, so it may use the spec's helpers.
It is judged with the other stand-ins, and still judged when
`{:adequacy false}` turns those off. Before the code exists it stands in
for the unwritten fn, and each law that calls no other unwritten fn is
run with it: when all of them hold, the spec says so then.

### Brands

Two values of one base type can still mean different things: a price in
cents and a quantity are both naturals, and a fn that swaps them has
types that fit. A brand is a type no other brand stands in for:

```clojure
(brand Cents Nat)
(brand Qty Nat)
(brand Percent [p Nat] (<= p 100))   ; a brand with a predicate

(ann charge     [Cents Qty -> Cents])
(ann line-total [{:price Cents, :qty Qty} -> Cents])
```

To the laws and the generators a brand is a refinement. The static check
also follows each branded value -- a parameter, a `let` local, a signed
fn's result, a record field read with a keyword or `get` -- and fails
where it reaches a place that expects another brand: an argument, a
record field set with `assoc` or written in a map literal, or the fn's
result:

```
Writ: in `line-total`, `charge` argument 1 (price) must be a Cents, but is `(:qty line)`, a Qty: two brands are never the same, even of one base type
```

Brands go inside other types too: an element read from a `(Vec Cents)`
with `first`, `nth` or `get` is a Cents, a `(Vec Qty)` is not a
`(Vec Cents)`, and an element added with `conj` or `cons`, written in a
vector literal, or put in a `data` constructor's branded field, `[:Priced
c]`, is checked against its place.

Laws alone often miss this: `charge` multiplies, so the swap gives the
same number. A value with no brand -- a literal, a sum, a value read out
of a collection -- may go anywhere, since plain Clojure has no
constructor to put a brand on.

### Totality

A proof holds for every input on which the law's terms return, so a law
proved for every input says nothing about the inputs where the code
throws. writ closes that gap with a law per signed fn of the target,
`f:total`: on every input its ann admits, and its `:requires` holds of,
`f` returns without throwing. A fn no law mentions is still run, and a
fn whose laws are all proved can still fail here:

```
law `pair-at:total` fails for
  i = 64
  v = [0 0 0 ... 0]   (65 elements)
  `pair-at` must return, without throwing, on every input its ann admits
  (or (pair-at v i) true) => threw: java.lang.IndexOutOfBoundsException
  (found by the solver, when no test did, and confirmed by running the code)
```

No trial built a vector that long; the solver found it while trying to
prove the law, and running the code there confirmed it.

The law is proved by running the fn on symbolic values with every throw
noted: `nth` past the end, a field of nil, division by zero, a `:requires`
broken. A call of a fn already proved total is taken at its totality: its
arguments must be shown to fit its parameter types and meet its
`:requires`, and its result is some value of its return type. Inside a
recursive fn the recursive call is taken the same way, by induction on the
measure the static check proved it descends by. A recursive call whose
arguments may leave the fn's domain is not taken at its totality:

```clojure
(ann countdown [Nat Int -> Nat] {:requires (fn [n k] (<= n k))})

(defn countdown [n k]
  (if (pos? n) (countdown (dec n) (- k 2)) (nth [1 2 3] (min k 2))))
```

fails `countdown:total`. A fn that walks a collection of unknown length is
beyond symbolic evaluation, so its totality stays tested.

A fn a law says throws, with `(throws? (f ...))`, is partial by design, and
gets no totality law. Narrow a fn's domain with `:requires` or a
refinement instead of letting it throw where its ann says it returns.

Totality is an obligation, `total.f`. Under `{:require :proved}` it only
has to be tested, since collection walks would otherwise need proofs
writ cannot give; `{:require :total}` asks for every law to be proved,
each fn's totality included. A totality law writ only tested meets
`:require :total` when writ's kernel checks it (`{:kernel true}`, see
[Laws checked by writ's kernel](#laws-checked-by-writs-kernel)); the
report then counts that fn as proved total, by the kernel. `attest` counts
going from `:total` to `:proved` as lowering what each totality law
requires.

### Helper recommendations

A spec helper can return a value that is technically well typed but meaningless
at a particular input. Declare the inputs that make its result meaningful with
`recommends`:

```clojure
(defn drop-last* [xs]
  (if (seq xs) (vec (butlast xs)) nil))

(recommends drop-last* [xs]
  (seq xs))
```

When a law, example, or instrumented call reaches `drop-last*` with `[]`, the
check fails with a message like:

```text
recommends drop-last* (seq xs), but was called with [[]]
```

The report includes the law or example that reached the helper. A predicate
that throws is also a failure and includes the helper arguments. Recommendations
are checked only on calls reached by `check`, `check!`, `instrument`, or `vet`;
an unused helper has no obligation. `unstrument` and every check's cleanup path
restore the original helper, including nested checks and caller instrumentation.

This is deliberately not a proof precondition. Recommendations generate no
symbolic obligations, do not change target `:requires`, and do not treat the
predicate as a lemma. `plan` displays them, and `vet` uses them to catch spec
misuse before an implementation exists. Helpers must be defined in the spec
namespace with one fixed arity; referred/core vars, target functions,
multi-arity and variadic helpers, and automatic datatype accessors are outside
this increment.

### Termination measures

Recursive code normally needs no extra syntax. writ first tries structural
descent: parameters destructured, or shrunk by a guarded `dec`, `rest`, `next`
and their supported forms. When that fails and the parameters are integers
(`Nat` or `Int`), it reads candidate measures off the fn's own `if` tests:
`(< i n)` gives `(- n i)`. A candidate counts only when every self-call
provably decreases it, with a solver certificate that replays. So this needs no
annotation:

```clojure
(defn sum-evens-from [n i]
  (if (< i n)
    (+ i (sum-evens-from n (+ i 2)))
    0))
```

A measure from a guard needs an ordering test such as `(< i n)`. When
termination depends on a quantity no guard names, give `ann` a
Verus-style `:decreases` measure. Here the guard is `not=`, which says
nothing of which way `i` goes:

```clojure
(defn upto [n i]
  (if (not= i n)
    (inc (upto n (inc i)))
    0))

(ann upto [Nat Nat -> Nat]
  {:requires (fn [n i] (<= i n))
   :decreases [(- n i)]})
```

Don't write a measure writ finds: try without, and add one when the
check says a call `does not descend`.

Each self-call must make the measure smaller lexicographically. With
`:decreases [m n]`, either `m` decreases and `n` may do anything, or `m` stays
equal and `n` decreases. The decreasing value at the callee must also be
nonnegative, so no call may take the measure below zero. The proof may use the
call site's arithmetic guards and the caller's `:requires`. The recursive
arguments must also satisfy the callee's `:requires`: a false precondition at
the next entry cannot make termination vacuously true.

A measure is a nonempty vector of expressions over the fn's parameters and
their `let` aliases. In the linear integer fragment (integer literals, `+`,
unary and binary `-`, `inc`, `dec`, multiplication by an integer literal, and
`quot`, `rem` or `mod` by a nonzero integer literal), writ proves each
recursive call directly with its solver and accepts the result only when the
certificate replays. An invalid call reports the substituted measure and a
parameter counterexample when one is available. Any other measure, such as
`(count xs)` or `(* n n)`, becomes proof-required laws, as described below.

Like structural descent, a measure proves termination for arguments of the
declared types. writ's types are gradual, so a value whose type is unknown
statically, such as the ratio `(/ n 2)`, can reach an `Int` parameter.
Instrumentation catches it at runtime; the static check does not.

Explicit measures govern self-calls and a tail `recur` that rebinds the fn's own
parameters. A `loop`/`recur` uses the loop rules below, and a named local fn
always keeps the structural rule. Fns that call each other use the
structural rule only, as described under Mutual recursion. `plan` prints the measure with the signature. This
evidence concerns termination only; behavioral laws still need their own tests
or proofs.

### Termination laws

Structural descent covers `rest`, `next`, `drop` and `dec` under a test, so
a walk down a list needs no measure. One outside the linear fragment, such
as `(count xs)` for a descent writ cannot see in the code's shape, needs
no extra declaration beyond the measure. Each named
self-call or function-tail `recur` generates a law named `walk-list:decreases:1`,
`walk-list:decreases:2`, and so on in source walk order. The law contains the
call's exact path conditions, caller `:requires`, actual arguments, and
lexicographic measure obligation, and the ordinary prover proves it:

```clojure
(ann walk-list [(List Nat) -> Nat]
  {:decreases [(count xs)]})
```

Every generated law **requires proof**, even under `{:prove false}` or
`{:require :tested}`. An unproved one fails the report with the call, the
substituted measure and the goal the prover got stuck on. There is no fallback
to runtime sampling, structural descent, or the linear solver.

When the prover needs help, put a lemma in the proof namespace and cite it.
`decreases-via` gives a hint to every termination law of one fn, while an
ordinary `hint` on a generated name takes precedence for that call alone:

```clojure
(proof-of my.walk-list-spec)

(lemma count-rest
  (forall [xs (List Nat)]
    (=> (seq xs)
        (and (<= 0 (count (rest xs)))
             (< (count (rest xs)) (count xs))))))

(decreases-via walk-list {:use [count-rest]})       ; every call of walk-list
(hint walk-list:decreases:1 {:use [count-rest]})    ; or just this one
```

The hint map accepts the same `:use`, `:induct`, `:vary`, `:strategy`, and
`:fuel` options as `hint`. Next-entry `:requires` and `Nat` preservation remain
separate mandatory checks. If their linear translation is unsupported, they
become proof-required companion laws too. An unreachable recursive branch may
be proved without a runtime hypothesis witness, since it cannot affect
termination; a concrete runtime counterexample still fails. Termination laws do
not participate in impostor adequacy, but their ordinary runtime tests, proof
traces, caches, assumption closure, and bundle replay remain in force.

Some nonlinear facts exceed the ordinary prover. State those as an explicit
`(assume name proposition)` in the spec and name the assumption in `:use`. The
report and bundle then show that external trust in `assumptions-used` rather
than disguising it as a proof.

This covers self-calls, function-tail `recur`, and the measure of a
`loop-spec` (see [Loops](#loops)); measures on fns that call each other and on
named local fns remain unsupported. See
`test/writ/spec_demo/termination_count_spec.clj` and
`test/writ/spec_demo/termination_square_spec.clj` for complete examples.

### Loops

A `loop` terminates by structural descent, or, like a recursive fn, by a
measure read off its guard and certified. This loop needs nothing:

```clojure
(defn sum-evens [n]
  (loop [i 0 acc 0]
    (if (< i n)
      (recur (+ i 2) (+ acc i))
      acc)))
```

Use `loop-spec` when a loop needs an invariant to prove the fn's `:ensures`, or
a measure no guard names. The implementation remains plain Clojure; the
contract belongs beside the fn's `ann`:

```clojure
(ann count-to [Nat -> Nat]
  {:ensures (fn [n r] (= r n))})

(loop-spec count-to [i sum]
  {:invariant (fn [i sum] (and (<= i n) (= sum i)))})
```

The invariant says only what writ cannot find: `i` stops at `n`, and
`sum` follows it. That `i` never goes below zero writ knows already,
since it proves every `Nat` binding stays nonnegative, and the measure
`(- n i)` it reads off the guard.

The binding vector is positional. Here `i` and `sum` mean the loop's first and
second bindings even if the implementation calls them `x` and `acc`; the
invariant and measure may also use the fn's parameters. Both keys are optional.
Without `:invariant` it is `true`. Without `:decreases` writ reads a measure off
the guard, here `(- n i)`, and keeps it only if its certificate checks. Give
`:decreases [(- n i)]` explicitly when no guard yields one. Measures are
lexicographic and use the same linear integer fragment as `ann :decreases`.
Invariants support integer comparisons and arithmetic, booleans, `and`, `or`,
`not`, `if`, and `let` in that fragment.

The supported shape is one tail `loop` whose body branches, through `if`,
`cond`, `when`, `case`, `let` and `do`, to tail `recur`s and normal return
expressions. Each `recur` and each exit has its path: the tests on the way
to it, a `case` arm's as `(= scrutinee constant)` and its default's as the
negation of every arm's. A loop can branch to as many `recur`s as it needs:

```clojure
(defn pairs [n]
  (loop [i n k 0]
    (if (pos? i)
      (if (>= i 2)
        (recur (- i 2) (inc k))
        (recur (dec i) (inc k)))
      k)))

(loop-spec pairs [i k]
  {:invariant (fn [i k] (<= k (- n i)))
   :decreases [i]})
```

Every `recur` must be in tail position, at the end of its path, and there
must be at least one path that exits. This must hold after macroexpansion
too: a `doseq` in an exit, or a macro that writes a `recur` somewhere else,
takes the loop outside it. A `case` with no default throws when no arm
matches, so that path has no exit to prove. A loop binding gets an integer
measure only when its initial value is an integer literal, an integer
parameter, or core integer arithmetic on those, never `/`, `double` or a
user fn. Nested or multiple loops, local fns, early returns, and nonlinear
invariants are rejected explicitly rather than sampled or skipped. A path
test the solver cannot read, such as `(seq ys)` or `(= state :idle)` on a
keyword binding, is left out of what the certificates assume, which only
makes them harder to prove.

A `:decreases` outside the linear fragment, such as `(count ys)` or
`(* i i)`, or any measure of a fn named by `decreases-via`, is proved as the
laws `f:loop-decreases:N` instead of certificates, one per `recur` in the
order they appear, exactly like a recursive fn's `f:decreases:N`:
proof-required, hinted by `decreases-via f` or `hint f:loop-decreases:2`,
and never downgraded to tests. Each law quantifies over the fn's parameters
and the loop bindings the measure reads, under `:requires`, the invariant
and the tests on the way to its `recur`:

```clojure
(loop-spec steps [i k]
  {:decreases [(* i i)]})

(assume square-shrinks          ; nonlinear: beyond the prover
  (forall [i Nat]
    (=> (pos? i)
        (and (<= 0 (* (dec i) (dec i)))
             (< (* (dec i) (dec i)) (* i i))))))

;; proof namespace
(decreases-via steps {:use [square-shrinks]})
```

A binding the law reads must keep one type round the loop: a `Nat` or `Int`
binding rebound to integer arithmetic, a list rebound to its `rest` or
`next`, or any binding left as it is, at every `recur`; anything else is
refused. A path test on a binding the law cannot quantify is left out. If
a law fails on a value, the fn may not terminate, so writ does not run it
in the other laws' trials (they fail with "not run"). An event loop over a
list of keywords gets a law per arm, with no lemma:

```clojure
(defn tally [events]
  (loop [evs events n 0]
    (if (seq evs)
      (case (first evs)
        :inc (recur (rest evs) (inc n))
        :add2 (recur (rest evs) (+ n 2))
        :reset (recur (rest evs) 0)
        (recur (rest evs) n))
      n)))

(loop-spec tally [evs n]
  {:decreases [(count evs)]})
;; tally:loop-decreases:3 is
;; (forall [evs (List Keyword)]
;;   (=> (and (seq evs) (= (first evs) :reset))
;;       (and (<= 0 (count (rest evs))) (< (count (rest evs)) (count evs)))))
```

See `test/writ/spec_demo/loop_lemma_spec.clj`,
`test/writ/spec_demo/loop_lemma_count_spec.clj` and
`test/writ/spec_demo/loop_events_spec.clj`.

Writ proves four things with replaying solver certificates:

- **Entry:** the initial bindings and the fn's `:requires` establish the
  invariant.
- **Preservation:** at each `recur`, the current invariant and the tests on
  its path imply the invariant on the recurred values. Every inferred `Nat`
  binding is separately proved to stay nonnegative there, so later
  iterations may rely on that fact.
- **Termination:** at each `recur`, under the same hypotheses, the measure
  decreases lexicographically and its decreasing component stays
  nonnegative (or, as above, the law `f:loop-decreases:N` says so).
- **Exit:** at each exit, the invariant and the tests on its path imply the
  fn's `:ensures`, with that return expression substituted for its result.

A failure names its stage, and in a loop with several `recur`s or exits,
which one and its path:

```text
Writ: recur does not decrease the loop measure at recur 1 of 2, (recur i (inc k)) when (pos? i) and (>= i 2), is not satisfied; obligation ...
```

It shows the obligation and solver counterexample when
one exists, and says what to inspect. In particular, an exit counterexample
does not uniquely blame the guard, invariant, return expression, or
postcondition. Unsupported formulas and unknown solver results fail the static
check; they are not treated as success.

A valid exit certificate makes `f:ensures` **proved**, not merely tested, while
its generated runtime tests and impostor checks still run. Bundles carry the
loop source, the contract (with any inferred measure), and every stage's
certificate. Replay regenerates the obligations from the law proposition and
implementation, then checks the certificates without proof search. `plan`
prints the loop contract. A bundle whose loop measure is proved by laws
must hold every `f:loop-decreases:N` the loop's source gives, each stating
what writ regenerates from it.

### Refinements

A refinement is a type and a predicate. With no predicate it is a name
for a type, `(refine Ball (Tuple Column Row Pace Spin))`, which may still
take `{:build f}`:

```clojure
(refine Paddle [y Int] (<= 0 y (- H PH)))
(refine Ball   [b (Tuple Column Row Pace Spin)] true)
(refine Green  [l (Tuple Keyword Nat)] (and (= :Green (first l)) (<= (second l) GREEN)))
```

It goes wherever a type goes: in an `ann`, a `forall`, a graph's states,
another refinement. Its values are generated to satisfy it -- an integer
range is found once and sampled near its bounds and the spec's own
numbers, where code tends to break -- so a law never folds random inputs
into shape. The prover takes the predicate as a hypothesis, and the
static check sees the base type. `refine` also defines the predicate, as
`Paddle?`, for laws to use.

Other values are found by drawing from the base type and keeping those
that meet the predicate. A field the predicate pins is set before the
predicate judges the value: in `(refine Placed [o Order] (and (= :placed
(:status o)) (unpaid? o)))`, with `(defn unpaid? [o] (and (zero? (:paid
o)) (zero? (:refunded o))))`, the drawn order gets `:status :placed` and
zero amounts, read through the spec's one-line fns. `(= c (:k o))`,
`(zero? (:k o))`, `(nil? (:k o))` and `(= (:a o) (:b o))` pin a field, and
`(first t)`, `(second t)` and `(nth t i)` a tuple's position. A predicate
a random value rarely meets in any other way
starves: a receipt whose total is the sum of its items, a library whose
members' loan counts match the copies they hold. The check fails, naming
the refinement, when 5000 candidates in a row are refused, or when fewer
than one in 200 of the candidates of size 20 or more meet it: the values
it finds then are the few small ones a draw happens on, a receipt with no
items, and the laws would be tested on little else. Once a refinement
starves, the rest of the check's draws of it fail at once. `{:build f}` names a fn
of the spec that makes any value of the base type one of the refinement,
and its values are drawn through it:

```clojure
(defn settle [r] (assoc r :total (reduce + 0 (:items r))))

(refine Receipt [r {:items (Vec Nat), :total Nat}] (= (:total r) (reduce + 0 (:items r)))
  {:build settle})
```

The predicate still decides: a built value it rejects is a mistake in
the builder, and the check says so.

When a fn returns a value outside its refinement, the report says which
rule it breaks. writ follows the predicate through the spec's helpers of
one expression, through `and` to the clause that fails, and through
`every?` and `not-any?` to the element that breaks them:

```
`lend` returns Lib, but returned {...} for arguments [...]: it breaks
(= (:loans m) (lent-to l (:id m))), at (:members l) key 0, m = {:id 0, :loans 0},
(:loans m) => 0, (lent-to l (:id m)) => 1
```

Every law that runs into such a value fails because of it, so the report
names the fn first, once, with the laws it explains, and shows one of
them in full: `` `lend` returns values outside Lib: fix it first; laws
that fail because of it: desk:lib:lend, lending-marks-the-copy ``. The
other failures follow.

Whichever way a refinement's values are made, writ sets one of their
integers, now and then, to a number the code or the spec mentions, or
one either side of it, and keeps the change when the value is still one
of the refinement. Those are the inputs that tell `<` from `<=`: a
member owing exactly the 500 at which borrowing stops. A law that is only
tested is also run where a sum or other computed term it compares with a
number equals that number or one either side, at inputs the solver finds.

### The state graph

The state graph, `machine` and `flow` are the older forms of a graph.
Behaviour specs (see [Behaviour specs](#behaviour-specs)) are to replace
all three, and a migration doc is coming; until then they work as
described here, in a spec without `:in` or `:out`.

A spec's states are types, refinements most often, and its steps are the
`ann`s of the fns that move between them. An ann from a declared type --
a refinement, a brand or a `data` type -- into one is a step: from the
state its state parameter takes to the states its result may be in.

```clojure
(ann tick [Green -> (Or Green Yellow)])
(ann tick [Yellow -> (Or Yellow Red)])
(ann tick [Red -> (Or Red Green)])

(graph signal
  {:start  [Green [:Green 0]]
   :before [[Yellow Red]]})
```

A fn that steps from several states has an ann for each, and its
signature is their join: `tick` takes `(Or Green Yellow Red)`. A call must
fit one of its anns, and its result must fit that ann's result. The
state parameter is the first of a declared type, else the first: `(ann
insert [Nat Sorted -> Sorted])` steps from `Sorted`. The `graph` form
holds only the rules, naming states by their types; a state goes by its
type's name in lower case, `InStock` as `:in-stock`, in law names and in
`invariant`. A spec with no rules may leave the graph form out, or write
`(graph name {})` to name the graph, which otherwise takes its target's
name.

A `data` type's constructors are states too. With `(data Door (Opened
Nat) (Shut Nat))`, `Opened` is the doors built with `Opened`, so `(ann
close [Opened -> Shut])` is a step with no refinement written, and the
prover reads `Opened?` as `(= :Opened (first d))`. A refinement the spec
writes of the same name stands in its place.

Not every ann is a step. One whose result is plain -- a query, a count --
or that builds a value from plain types is a signature only, and so is
one over the type the states refine, `(ann pay [Parcel Nat -> Parcel])`
beside `(ann pay [Placed Nat -> Paid])`: it says what `pay` does with any
parcel, and the step says where a placed one goes. A result that is a
tuple of states leads back round: `(refine Added (Tuple Links String))`
gives `Added` the steps `first` to `Links`.

writ checks the graph three ways:

- **Each step is a law.** A step is an obligation named for the graph,
  the state and the fn, `signal:yellow:tick`, run and proved like any
  law: the fn takes every value of its state into one of the states it
  names, and it never throws. The law is the target's predicate applied
  to the call, `(Sorted? (isort xs))` read as `(ascending? (isort xs))`,
  so it is proved the way the spec's own laws are. A step that breaks it
  is reported with the state it breaks on:

  ```
  law `signal:yellow:tick` fails for
    l = [:Yellow 5]
    a tick from yellow must land in yellow or red
  ```
- **Each step is taken.** A step only bounds the code, and code that
  never leaves its state keeps every bound. So each target is also a
  law, `signal:green:tick->yellow`: some value of the state, and some
  arguments, land there. A signal stuck on green fails it:

  ```
  law `signal:green:tick->yellow` fails
    the graph says a tick can take green to yellow, but no generated green does
  ```
  Some steps no generated value takes, because their arguments must
  agree with each other: a reply answers a request only when it carries
  the alias the request made, and two values generated apart never share
  one. `:witnesses {[From To] [value arg ...]}` gives such a step an
  example, a value of `From` and the fn's other arguments, which the
  check tries before generating any:

  ```clojure
  (ann answer [Msg ReqId -> (Or Answered Unanswered)])

  (graph response
    {:witnesses {[Msg Answered] [[:a 1] [:Req :a :m :srv]]}})
  ```
- **The graph's own rules.** `:start` names a state, or `[State value]`
  with a value in it; every state must be reachable from it; `:final`
  states must be reachable from every state; `:never [A B]` says no path
  leads from A to B, and `:before [A B]` that every path from the start
  to B passes A. A rule may name a declared type no step reaches, a
  final state the code never gets to.

What that adds up to: with every step proved, `:never` and `:before`
hold for every run of the code, since a run only takes steps the graph
has. Reachability and `:final` are about the steps, each of which some
value of its state takes; they do not promise that a run from the start
gets there.

A state that is reached from the start and has no steps out must be
`:final`: absence of a way out is not the same as an end, so the graph
says which states a run may stop in. When a state reached from the start
can reach no final state, the report shows the loop that keeps it there:

```
graph `spin` breaks its own rules
  from :a no final state can be reached: it loops :a -> :b -> :a
```

**Invariants.** `(invariant g state [v] pred)` says what always holds of
a state's values, whichever step they came in by; the state is named by
its keyword, `:hot` for `Hot`. Every step that may land in the state
carries the predicate in its law, so a landing in `:hot` must be a `Hot`
and hold it too, and a `[State value]` start must satisfy it. Every step
out of the state may assume it: a step keeps an invariant when it holds
before the step, so one that holds only by induction, such as an even
count that climbs by two, is kept, and with the start holding it every
run does. A start named by its state alone, `:start Hot`, may be any
value of it, so steps out o