---
icon: material/book-alphabet
---

# DCB notation reference

Every construct of the [DCB notation](index.md), grouped like the help of the [:material-play-box-outline: DCB Playground](/playground/). The [advanced](#advanced) constructs, which are not needed to read most examples, are listed at the end. The [guide](index.md) introduces the notation step by step. This page describes version 11.0, see [what changed](index.md#changes-in-version-11).

The snippets are taken from one model about courses and students, which the build of this website checks like every example.

```dcb id="notation_reference" hidden="true"
model "Course reference"

// Types
@sensitive
tag type EmailAddress = string { pattern: "^[^A-Z]*$" }
tag type CourseId = string { pattern: "^c[0-9]+$" }
tag type StudentId = string
tag type ReservationId = string
type Capacity = integer { minimum: 0 }
type TimeSlot = string { pattern: "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}$" }
enum CourseStatus { NonExistent, Existent, Archived }
record PersonName { given: string, family: string, title?: string }
record SeatReservation { seats: integer, expiresAt: datetime }

// Events
event CourseDefined { tag courseId: CourseId, capacity: Capacity }
event CourseCapacityChanged { tag courseId: CourseId, newCapacity: Capacity }
event CoursePrerequisiteAdded { tag courseId: CourseId, tag requiredCourseId: CourseId }
event CourseRescheduled { tag courseId: CourseId, slots: TimeSlot[] }
event CourseArchived { tag courseId: CourseId }
/// Recorded by the first version of the course catalog.
@deprecated
event CourseImported { tag courseId: CourseId }
event SeatsReserved { tag courseId: CourseId, tag reservationId: ReservationId, seats: integer, expiresAt: datetime }
event SeatReservationCancelled { tag courseId: CourseId, tag reservationId: ReservationId }
event StudentRegistered { tag studentId: StudentId, name: PersonName, email?: string }
event StudentSubscribedToCourse { tag courseId: CourseId, tag studentId: StudentId }
event StudentUnsubscribedFromCourse { tag courseId: CourseId, tag studentId: StudentId }
event StudentWaitlistedForCourse { tag courseId: CourseId, tag studentId: StudentId }

// Groups
@icon("📚")
group Course (tag courseId: CourseId) {
  projection status: CourseStatus = NonExistent {
    on CourseDefined => set Existent
    on CourseArchived => set Archived
  }

  projection slots: TimeSlot[] = [] {
    on CourseRescheduled => set event.data.slots
  }

  derived projection seatsLeft: integer {
    CourseCapacity(courseId) - CourseSubscriptionCount(courseId)
  }

  derived projection hasSeatsFor (seats: integer): boolean {
    seatsLeft >= seats
  }
}

// Projections
projection CourseCapacity (tag courseId: CourseId): Capacity = 0 {
  on CourseDefined => set event.data.capacity
  on CourseCapacityChanged => set event.data.newCapacity

  scenarios {
    scenario "the capacity can be changed" {
      given CourseDefined { courseId: "c1", capacity: 10 }
      and CourseCapacityChanged { courseId: "c1", newCapacity: 15 }
      then CourseCapacity(CourseId("c1")) == 15
    }
  }
}

projection CourseSubscriptionCount (tag courseId: CourseId): integer = 0 {
  on StudentSubscribedToCourse => increment 1
  on StudentUnsubscribedFromCourse => decrement 1
}

projection CourseSubscribedStudentIds (tag courseId: CourseId): StudentId[] = [] {
  on StudentSubscribedToCourse => append event.data.studentId
  on StudentUnsubscribedFromCourse => remove event.data.studentId
}

projection CoursePrerequisiteIds (tag courseId: CourseId): CourseId[] = [] {
  on CoursePrerequisiteAdded {
    if event.data.courseId == courseId => append event.data.requiredCourseId
  }
}

projection CourseSeatReservation (tag courseId: CourseId, tag reservationId: ReservationId): SeatReservation = null {
  on SeatsReserved => set { seats: event.data.seats, expiresAt: event.data.expiresAt }
  on SeatReservationCancelled => set null
}

projection StudentSubscribedCourseIds (tag studentId: StudentId): CourseId[] = [] {
  on StudentSubscribedToCourse => append event.data.courseId
  on StudentUnsubscribedFromCourse => remove event.data.courseId
}

projection StudentExists (tag studentId: StudentId): boolean = false {
  on StudentRegistered => set true
}

projection StudentName (tag studentId: StudentId): PersonName = null {
  on StudentRegistered => set event.data.name
}

untagged projection CourseNumbering: CourseId = "c1" {
  on CourseDefined => set successor(event.data.courseId)
}

derived projection CourseIsFull (tag courseId: CourseId): boolean {
  CourseSubscriptionCount(courseId) >= CourseCapacity(courseId)
}

derived projection CourseSeatsLeft (tag courseId: CourseId): integer {
  CourseCapacity(courseId) - CourseSubscriptionCount(courseId)
}

derived projection CourseHasSeatsFor (tag courseId: CourseId, seats: integer): boolean {
  CourseSeatsLeft(courseId) >= seats
}

// Commands
@feature("Course management")
@icon("✨")
command DefineCourse(capacity: Capacity) {
  emit CourseDefined { courseId: CourseNumbering(), capacity }
}

@feature("Course management")
command ChangeCourseCapacity(courseId: CourseId, newCapacity: Capacity) {
  require Course(courseId).status == Existent
    else reject "Course is not active"
  require CourseSubscriptionCount(courseId) <= newCapacity
    else reject "Course has more subscriptions than that"

  emit CourseCapacityChanged { courseId, newCapacity }
}

@feature("Course management")
command AddCoursePrerequisite(courseId: CourseId, requiredCourseId: CourseId) {
  require CoursePrerequisiteIds(courseId) not contains requiredCourseId
    else reject "Course is already required"

  emit CoursePrerequisiteAdded { courseId, requiredCourseId }
}

@feature("Course management")
command ArchiveCourse(courseId: CourseId) {
  require Course(courseId).status == Existent
    else reject "Course is not active"

  for each studentId in CourseSubscribedStudentIds(courseId) => emit StudentUnsubscribedFromCourse { courseId, studentId }
  emit CourseArchived { courseId }

  scenarios {
    scenario "an archived course cannot be archived again" {
      given CourseDefined { courseId: "c1" }
      and CourseArchived { courseId: "c1" }
      when ArchiveCourse { courseId: "c1" }
      then rejected "Course is not active"
    }

    scenario "an existing course is archived" {
      given CourseDefined { courseId: "c1" }
      and StudentSubscribedToCourse { courseId: "c1", studentId: "s1" }
      when ArchiveCourse { courseId: "c1" }
      then StudentUnsubscribedFromCourse { courseId: "c1", studentId: "s1" }
      and CourseArchived { courseId: "c1" }
    }
  }
}

@feature("Course management")
command RescheduleCourse(courseId: CourseId, slots: TimeSlot[]) {
  alias course = Course(courseId)

  require course.status == Existent
    else reject "Course is not active"
  require course.slots not containsAny slots
    else reject "Course already takes place in one of these slots"

  emit CourseRescheduled { courseId, slots }
}

@feature("Students")
command RegisterStudent(studentId: StudentId, name: PersonName, email?: string) {
  require StudentExists(studentId) is false
    else reject "Student is already registered"

  emit StudentRegistered { studentId, name, email }
}

@feature("Enrolment")
command ReserveSeats(courseId: CourseId, reservationId: ReservationId, seats: integer, now: datetime) {
  alias course = Course(courseId)

  require course.status == Existent
    else reject "Course is not active"
  require course.seatsLeft - sum(CourseSeatReservation(courseId, *).seats where value.expiresAt > now) >= seats
    else reject "Not enough seats left"

  emit SeatsReserved { courseId, reservationId, seats, expiresAt: now + 15m }
}

@feature("Enrolment")
command CancelSeatReservation(courseId: CourseId, reservationId: ReservationId) {
  require CourseSeatReservation(courseId, reservationId) is not empty
    else reject "Reservation does not exist"

  emit SeatReservationCancelled { courseId, reservationId }
}

@feature("Enrolment")
command SubscribeStudentToCourse(courseId: CourseId, studentId: StudentId) {
  alias subscribedCourseIds = StudentSubscribedCourseIds(studentId)

  require Course(courseId).status == Existent
    else reject "Course is not active"
  require StudentExists(studentId) is true
    else reject "Student is not registered"
  require CourseSubscribedStudentIds(courseId) not contains studentId
    else reject "Student is already subscribed"
  require count(subscribedCourseIds) < 10
    else reject "Student is subscribed to too many courses"

  if CourseIsFull(courseId) is true => emit StudentWaitlistedForCourse { courseId, studentId }
  else => emit StudentSubscribedToCourse { courseId, studentId }
}
```

## Text

### `model` { #model }

The model's name, once per text.

```dcb-fragment
model "Course reference"
```

### Comments { #comments }

```dcb-fragment
// a line comment
/* a block comment */
```

Comments are for the reader only. The DCB Playground does not store them, so they get lost once a text is applied. A line starting with `///` is not a comment but a [description](#notes), which is stored.

### Literals { #literals }

```dcb-fragment
"text"  42  1.5  true  false  null  15m  ["c1", "c2"]  { given: "Ada", family: "Lovelace" }
```

Values are written as JSON, except for a [duration](#datetime) like `15m`. Keys of objects may be written without quotes. Members of an [`enum`](#enum) are written without quotes wherever the type is known. A value of a [tag type](#tag-type) may be written with its type, `CourseId("c1")`, and has to be where a [read](#read) is given one.

### Annotations { #annotations }

| Annotation | On | Effect |
|---|---|---|
| `@icon("📚")` | events, commands, [groups](#group) | the symbol the playground shows it with |
| `@feature("Enrolment")` | commands | the feature group the playground lists it under |
| `@tagSchema("{type}={value}")` | tag types | how a Tag of the type is written, see [`tag type`](#tag-type) |

```dcb excerpt="notation_reference" show="command DefineCourse"
```

Annotations change how the DCB Playground presents a definition, not what it means. An annotation stands on the line before the definition. See also [notes](#notes).

## Data

### `tag type` { #tag-type }

```dcb excerpt="notation_reference" show="type CourseId, type StudentId"
```

An identifier that can be a [Tag](../specification.md#tag). The type's name is the key of the Tag: the value `"c1"` is the Tag `CourseId:c1`. Only a value of a tag type can be a Tag.

The constraints after the base type are optional, see [`type`](#type). With `@tagSchema("{type}={value}")` a Tag is written differently, `{type}:{value}` is the default.

### `event` { #event }

```dcb excerpt="notation_reference" show="event CourseDefined, event StudentRegistered"
```

An [Event](../specification.md#event), named in the past tense, with its properties:

| Property | Meaning |
|---|---|
| `capacity: Capacity` | a property, typed with a declared type or a basic one (`string`, `number`, `integer`, `boolean`) |
| `email?: string` | optional: `null` when not set |
| `slots: TimeSlot[]` | a list |
| `expiresAt: datetime` | a point in time, see [`datetime` and `duration`](#datetime) |
| `tag courseId: CourseId` | a Tag of the Event, see [`tag`](#tag) |

### `tag` { #tag }

```dcb excerpt="notation_reference" show="event StudentSubscribedToCourse"
```

Marks a property of an Event as one of its Tags. The property has to be of a [tag type](#tag-type). An Event has no other Tags than the ones it marks, and a property of a tag type always has to be marked.

| Mark | Meaning |
|---|---|
| `tag courseId: CourseId` | the value is a Tag |
| `tag courseIds: CourseId[]` | every element of the list is a Tag |
| `copy: Copy tag bookId` | a field of a [record](#record) is a Tag |
| `items: Item[] tag each productId` | every element of a list of records is a Tag, by one of its fields |

## State

### `projection` { #projection }

```dcb excerpt="notation_reference" show="projection CourseCapacity, projection CourseSubscribedStudentIds"
```

A fold over Events: the Tags it is kept by, the value's type, the initial value, and one handler per Event type. `CourseCapacity` is kept per course: read for `"c1"`, it only sees Events tagged `CourseId:c1`. A projection with several Tags, `(tag courseId: CourseId, tag studentId: StudentId)`, only sees Events with all of them.

See [projections](../topics/projections.md) for the concept.

### `untagged` { #untagged }

```dcb excerpt="notation_reference" show="projection CourseNumbering"
```

A projection without Tags, which sees all Events of the types it handles. A projection either names its Tags or says it has none.

### `on` { #on }

| Handler | Effect |
|---|---|
| `on E => set <value>` | replaces the value |
| `on E => increment 1`, `on E => decrement 1` | changes a number (`integer`, `number` or a [`type`](#type) based on one) |
| `on E => append <value>`, `on E => remove <value>` | changes a list |

The value has to be of the type the projection holds. The set of operations is fixed, because the DCB Playground analyses them. A handler can [branch](#handler-if), and a [derived projection](#derived) works out a value from others.

### `event.data` { #event-data }

```dcb-fragment
on CourseDefined => set event.data.capacity
```

A property of the Event being handled. `event.data.name.family` is a field of a [record](#record). Besides that, a handler's value is a [literal](#literals), an enum member or a record, `set { seats: event.data.seats, … }`.

## Behaviour

### `command` { #command }

```dcb excerpt="notation_reference" show="command ChangeCourseCapacity"
```

What can be done and how it is decided: the command's name and properties (`?` optional, `[]` a list), then its [aliases](#alias), [conditions](#require) and [Events](#emit). The steps run from top to bottom. A command can also [branch](#if) and [loop](#for-each).

### Reads { #read }

```dcb-fragment
CourseCapacity(courseId)
CourseNumbering()
CourseCapacity(CourseId("c1"))
Course(courseId).status
StudentName(studentId).family
```

The value of a projection, for a value of each of its Tags and then of each of its arguments (see [`derived`](#derived)), in the order the projection declares them. An [untagged](#untagged) projection is read with `()`, and one that belongs to a [group](#group) through the group. If the value is a [record](#record), `.family` reads one of its fields. A value is a property of the command, an alias, another read or a literal of the [tag type](#literals).

A read can be written wherever a value is: in a condition, in an Event's property, or as the value of another read. The same read written twice is read once. A read is only made once a step needs it.

### `alias` { #alias }

```dcb-fragment
alias subscribedCourseIds = StudentSubscribedCourseIds(studentId)
```

A name for a [read](#read) or a [group](#group), for conditions and Events that use it more than once. It does not read anything where it is written: which Events a command reads follows from what its conditions and Events use.

### `require` { #require }

```dcb excerpt="notation_reference" show="command SubscribeStudentToCourse"
```

A condition that has to hold, otherwise the command is rejected with the message after `else reject`. The message is required, on the same line or the next. It is static text, one line, by convention in sentence case without a full stop. Several conditions may share a message: the messages are the complete set of reasons a command can be rejected for, and a scenario names a rejection by its message.

Operands are properties of the command (`studentId`), reads, projections of an aliased [group](#group) (`course.status`), literals and enum members. Numbers can be added and subtracted, `CourseSeatsLeft(courseId) - 1 >= seats`, and so can [times](#datetime).

| Condition | Meaning |
|---|---|
| `a == b`, `a != b`, `<`, `<=`, `>`, `>=` | comparison |
| `x in [Draft, Published]`, `x not in […]` | one of a list of values |
| `xs contains x`, `xs containsAny ys` | lists |
| `s startsWith "c"`, `s endsWith "1"` | strings |
| `count(xs) < 10` | the length of a list, a number like any other |
| `x is empty`, `x is not empty` | an empty string or list, or `null` |
| `b is true`, `b is false` | booleans |
| `not a < b`, `xs not contains x` | negation |
| `a and b`, `a or b`, `a and (b or c)` | combined conditions, `and` binds tighter |

### `emit` { #emit }

```dcb excerpt="notation_reference" show="command DefineCourse"
```

Appends an Event, unless the command is rejected. Each property is taken from a property of the command, a read, an alias, a literal or a computation (`now + 15m`), or builds a [record](#record): `name: { given, family }`. `capacity` is short for `capacity: capacity`. All Events of a command are appended atomically.

### Consistency boundary { #consistency-boundary }

Never written. Each read contributes the Event types of the projection it reads, with the Tags it is read for. If a command [branches](#if), only the reads that were made count. The Events are appended with an [Append Condition](../specification.md#append-condition) that fails if an Event matching that Query was appended since the command read. See [from notation to DCB](index.md#from-notation-to-dcb) in the guide.

## Scenarios

### `scenario` { #scenario }

```dcb excerpt="notation_reference" show="command ArchiveCourse"
```

An example that pins behaviour down. The scenarios of a command or projection sit in one `scenarios { … }` group at its end. The name is optional.

| Line | Meaning |
|---|---|
| `given E { … }` | an Event already appended. Values are JSON, enum members without quotes |
| `when C { … }` | the command and its properties |
| `then E { … }` | the Events appended |
| `then nothing` | no Event appended |
| `then rejected "<message>"` | the message the command was rejected with |
| `and E { … }` | a further Event after `given` or `then` |

A scenario reads as a sentence: `given`, `when` and `then` are each said once, and further Events continue with `and`. Every scenario states its `then`; the DCB Playground offers to write in what the model does.

A scenario leaves out every property its outcome does not depend on, except for Tags. If the model reads a property that was left out, the scenario fails and names it. A `then` only compares the properties it lists.

### Projection scenarios { #projection-scenario }

```dcb excerpt="notation_reference" show="projection CourseCapacity"
```

A scenario of a projection asserts the value the `given` Events fold to, [read](#read) for the Tags it names. For the projection of a group, that is `then Course(CourseId("c1")).status == Existent`.

## Advanced

The constructs below are not needed to read most examples. They are listed in the same order as the ones above.

### `json` <span class="dcb-badge">advanced</span> { #json data-toc-label="json" }

```dcb-fragment
// Written as JSON: …
command Foo json { … }
```

A definition the notation cannot express is written as the JSON the DCB Playground stores, under a comment explaining why. Examples on this website never contain one. See [the guide](index.md#json-fallback).

### `type` <span class="dcb-badge">advanced</span> { #type data-toc-label="type" }

```dcb excerpt="notation_reference" show="type Capacity, type TimeSlot"
```

A named type based on `string`, `number`, `integer`, `boolean`, `object`, `array` or `null`, optionally followed by JSON Schema keywords that constrain it, or based on [`datetime` or `duration`](#datetime), like `type Deadline = datetime`. `type Point = { …schema… }` declares a type by a complete JSON Schema.

### `enum` <span class="dcb-badge">advanced</span> { #enum data-toc-label="enum" }

```dcb excerpt="notation_reference" show="enum CourseStatus"
```

A fixed set of values. The members are strings and are written without quotes wherever the type is known: `set Existent`, `Course(courseId).status == Existent`. The DCB Playground draws a projection of an enum as a state machine, see [lifecycles](index.md#lifecycles) in the guide.

### `record` <span class="dcb-badge">advanced</span> { #record data-toc-label="record" }

```dcb excerpt="notation_reference" show="record PersonName"
```

A value with fields, each typed with a basic or declared type, `?` marks an optional one. A record has no identity of its own. A record, or a list of them, can tag an Event by one of its fields, see [`tag`](#tag).

A projection can hold a record if every handler replaces it as a whole, `CourseSeatReservation` is an [example](#open-read).

### `successor` <span class="dcb-badge">advanced</span> { #successor data-toc-label="successor" }

```dcb-fragment
on CourseDefined => set successor(event.data.courseId)
```

The value following another one: `7` → `8`, `c1` → `c2`, `inv-009` → `inv-010`. See [numbering](index.md#numbering) in the guide.

### `derived` <span class="dcb-badge">advanced</span> { #derived data-toc-label="derived" }

```dcb excerpt="notation_reference" show="projection CourseIsFull, projection CourseSeatsLeft, projection CourseHasSeatsFor"
```

A value worked out from other projections, without handlers or initial value. Its block holds one expression:

| Expression | Value |
|---|---|
| `A(courseId) >= B(courseId)` | a comparison, written like a [`require`](#require). Always a `boolean` |
| `A(courseId) - B(courseId)` | a computation with `+`, `-` or `*`, over two projections or numbers. An `integer` from two integers, a `number` otherwise |
| `min(A(courseId), 10)` | the smaller of two numbers, `max(…)` the larger |
| `A(courseId) + 15m` | a [time](#datetime) moved by a duration |
| `sum(P(courseId, *))` | a [collection function](#open-read) |

A longer expression is a chain of derived projections. If one side is `null`, a computation is `null`, too. A derived projection declares its Tags and passes them on to the projections it reads. A parameter without `tag`, like `seats`, is an argument: a [read](#read) gives it after the Tags, `CourseHasSeatsFor(courseId, 3)`, and the expression compares or computes with it by name, or passes it on to a read. An argument narrows nothing, unless it is passed on as a Tag of a read. Reading it reads its operands, each by its own Tags, so their Events are part of the Query. See [derived projections](index.md#derived-projections) in the guide.

### Fan-out <span class="dcb-badge">advanced</span> { #fan-out data-toc-label="Fan-out" }

```dcb-fragment
require ProductExists(each items.productId) is true
  else reject "Product does not exist"
```

`each` in front of a list reads once per element. A condition over the read has to hold for every element, and the Query contains one Query Item per element. `A(each xs) … or B(each xs) …` holds if one of the two holds for _all_ elements. To combine conditions per element, use [`for each`](#for-each). See [fan-out reads](index.md#fan-out-reads) in the guide.

### `group` <span class="dcb-badge">advanced</span> { #group data-toc-label="group" }

```dcb excerpt="notation_reference" show="group Course"
```

A name for projections that share one Tag. They are declared inside the group, in lower case and without Tags of their own. Outside, they are read through the group, `Course(courseId).status`, or through an alias:

```dcb-fragment
alias course = Course(courseId)

require course.status == Existent
  else reject "Course is not active"
```

A group is not stored, and it is not a consistency boundary: a command's Query contains only the Events of the projections it uses. `Course(each courseIds)` reads one instance per element, see [fan-out](#fan-out). See [groups](index.md#groups) in the guide.

### Arguments of a grouped projection <span class="dcb-badge">advanced</span> { #with data-toc-label="Arguments of a grouped projection" }

```dcb-fragment
require course.hasSeatsFor(seats: 3) is true
  else reject "Not enough seats left"
```

If a projection of a group takes arguments (see [`derived`](#derived)), a read gives them by name.

### `if` <span class="dcb-badge">advanced</span> { #if data-toc-label="if" }

```dcb-fragment
if CourseIsFull(courseId) is true => emit StudentWaitlistedForCourse { courseId, studentId }
else => emit StudentSubscribedToCourse { courseId, studentId }
```

Runs a step only if a [condition](#require) holds. What follows the `=>` is one `emit` or `reject "…"`, or a block of steps, `{ … }`. Of a chain with `else if` and `else`, only the first match runs.

A `reject` rejects the whole command. If no step appends an Event, the command still succeeds. See [branches](index.md#branches) in the guide.

### `if` in a handler <span class="dcb-badge">advanced</span> { #handler-if data-toc-label="if in a handler" }

```dcb excerpt="notation_reference" show="projection CoursePrerequisiteIds"
```

Applies an operation only if a condition holds. The condition compares a property of the Event with a Tag of the projection or a literal, with `==` or `!=`, combined with `and` and `or`. Separate `if`s all apply in order, a chain with `else` applies its first match.

It is required if an Event has two Tags of the type the projection is kept by, to tell which of them is meant. It does not change the Query. See [conditional handlers](index.md#conditional-handlers) in the guide.

### `for each` <span class="dcb-badge">advanced</span> { #for-each data-toc-label="for each" }

```dcb excerpt="notation_reference" show="command ArchiveCourse"
```

Runs once per element of a list, or per instance of an [open read](#open-read), and appends the Events in this order.

| Form | Meaning |
|---|---|
| `for each id in ids => emit …` | one Event per element |
| `for each id in ids { if … => emit … }` | a block of `emit` and `if`. A `reject` rejects the whole command |
| `for each id in P(x, *) => …` | one run per instance, `value` is the value of the projection |
| `for each (a, b) in P(x, *, *) => …` | one name per open Tag |

A list without elements appends nothing. Loops can't be nested. See [loops](index.md#loops) in the guide.

### Open reads and collection functions <span class="dcb-badge">advanced</span> { #open-read data-toc-label="Open reads" }

```dcb excerpt="notation_reference" show="projection CourseSeatReservation, command ReserveSeats"
```

`*` leaves a Tag of a projection open, at least one other has to be given. An open read stands for all instances whose value is not the initial one. It can only be used as the source of [`for each`](#for-each) or in a collection function:

| Function | Value | Without any instance |
|---|---|---|
| `count(P(x, *))` | the number of instances | `0` |
| `sum(P(x, *))` | the sum of the values | `0` |
| `min(P(x, *))`, `max(P(x, *))`, `average(P(x, *))` | the smallest or largest number, or the average | `null` |
| `any(P(x, *) where …)` | whether the condition holds for at least one | `false` |
| `all(P(x, *) where …)` | whether the condition holds for every one | `true` |
| `list(P(x, *))` | the values of the open Tag, as a list. Exactly one Tag can be open | `[]` |

`P(x, *).seats` computes with a field of a record. `where` filters the instances by `value` or `value.seats`, compared with properties of the command, aliases and literals. The Query contains the given Tags only, regardless of the `where`. See [open reads](index.md#open-reads) in the guide.

### `datetime` and `duration` <span class="dcb-badge">advanced</span> { #datetime data-toc-label="datetime and duration" }

```dcb-fragment
require OptInIssuedAt(token) + 24h > now
  else reject "Token has expired"
```

| Type | Written as |
|---|---|
| `datetime` | `"2026-01-01T12:00:00Z"`, RFC 3339 with a required offset |
| `duration` | `30s`, `15m`, `24h`, `7d` or `1h30m`. A day is always 24 hours, there are no months or years |

A `datetime` plus or minus a `duration` is a `datetime`. There is no clock: a command that needs the current time takes it as a property, `now: datetime`. See [time](index.md#time) in the guide.

### Notes <span class="dcb-badge">advanced</span> { #notes data-toc-label="Notes" }

```dcb excerpt="notation_reference" show="event CourseImported"
```

| Note | Meaning |
|---|---|
| `/// …` | a description, several lines are one text |
| `@assumption("…")` | a decision that was made where the requirements were silent |
| `@unresolved("…")` | a question that is still open |
| `@external("…")` | a rule the application checks before it handles the command |
| `@deprecated` | on an Event that is stored but no longer emitted |
| `@sensitive` | on a type with personal data, see [below](#sensitive) |

Notes stand on the lines before any definition and document it. They never change the consistency boundary. `@assumption`, `@unresolved` and `@external` can be repeated.

### `@sensitive` <span class="dcb-badge">advanced</span> { #sensitive data-toc-label="@sensitive" }

```dcb excerpt="notation_reference" show="type EmailAddress"
```

Marks the values of a [type](#type) or [tag type](#tag-type) as personal data. A Tag of such a type must not be stored in plain text: the application has to hash the value. In the model nothing changes, values are compared as before.
