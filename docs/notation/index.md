---
icon: material/code-braces
---

# DCB notation

The examples on this website are written in the *DCB notation*, a small text language for describing a DCB model: the Events of a system, the projections that fold them into state, and the commands that decide on that state and append new Events.

What makes it useful for DCB is what it does *not* contain: a command never states its consistency boundary. The notation says what a command reads, and the [Query](../specification.md#query) and [Append Condition](../specification.md#append-condition) are derived from that. Every example on this site shows the result in its "Consistency boundary" tab.

!!! warning "Experimental"

    The DCB notation is the text form of models in the [:material-play-box-outline: DCB Playground](/playground/) and, like the playground, it is subject to change.
    This page describes version 11.0, see [what changed](#changes-in-version-11).
    The source of truth is the playground's JSON format ([schema v11](/schemas/model/v11.json)): every construct of the notation is exactly one shape of that format, so a model can be turned into text and back without losing anything.

This page introduces the notation step by step. The first part covers the basics needed to read the examples. The second part, marked <span class="dcb-badge">advanced</span>, covers the rest of the language. Every keyword is listed in the [reference](reference.md).

## Basics

### A first model

The following model allows to define courses, each with a unique id:

```dcb id="notation_01"
model "Courses"

tag type CourseId = string

event CourseDefined { tag courseId: CourseId, capacity: integer }

projection CourseExists (tag courseId: CourseId): boolean = false {
  on CourseDefined => set true
}

command DefineCourse(courseId: CourseId, capacity: integer) {
  require CourseExists(courseId) is false
    else reject "Course already exists"

  emit CourseDefined { courseId, capacity }

  scenarios {
    scenario "Define course with existing id" {
      given CourseDefined { courseId: "c1" }
      when DefineCourse { courseId: "c1" }
      then rejected "Course already exists"
    }
    scenario "Define course with new id" {
      when DefineCourse { courseId: "c1", capacity: 15 }
      then CourseDefined { courseId: "c1", capacity: 15 }
    }
  }
}
```

It consists of four kinds of declarations, which may appear in any order, and the scenarios that test them. The rendered model is always printed the way the DCB Playground prints it: grouped by kind, under comments like `// Types`.

### Types

```dcb-fragment
tag type CourseId = string
```

A `type` gives a value a name. A type marked with `tag` is an identifier that can [tag](../specification.md#tag) an Event: its name is the key of the Tag, so the value `"c1"` becomes the Tag `CourseId:c1`. Only a value of a tag type can be a Tag.

### Events

```dcb-fragment
event CourseDefined { tag courseId: CourseId, capacity: integer }
```

An [Event](../specification.md#event) has a name in the past tense and a list of typed properties. A property is typed with a type declared in the model or with one of JSON's basic types: `string`, `number`, `integer`, `boolean`. `email?: string` is an optional property and `courseIds: CourseId[]` a list.

`tag` marks a property as one of the Event's Tags: `CourseDefined { courseId: "c1", … }` is tagged with `CourseId:c1`. An Event has no other Tags than the ones it marks, so its declaration says exactly which Tags it is appended with.

### Projections

```dcb-fragment
projection CourseExists (tag courseId: CourseId): boolean = false {
  on CourseDefined => set true
}
```

A [projection](../topics/projections.md) folds Events into a value. It has a value type and an initial value (`boolean = false`), and one handler per Event type it reacts to: `on CourseDefined => set true`.

In parentheses, it names the Tags it is kept by: `CourseExists` is a value per course, and for the course `"c1"` it only sees Events tagged `CourseId:c1`. A projection with several Tags only sees Events that have all of them. A projection that is kept for the whole Event log says so with `untagged`, see [numbering](#numbering).

The handlers are a fixed set of operations:

| Handler | Effect |
|---|---|
| `set <value>` | replaces the value |
| `increment <n>`, `decrement <n>` | changes a number |
| `append <value>`, `remove <value>` | changes a list |

A value is a literal (`true`, `0`, `"c1"`) or a property of the Event: `event.data.capacity`. It has to be of the type the projection holds: a `StudentId` can't be set where a `CourseId` is expected.

### Commands

```dcb-fragment
command DefineCourse(courseId: CourseId, capacity: integer) {
  require CourseExists(courseId) is false
    else reject "Course already exists"

  emit CourseDefined { courseId, capacity }
}
```

A `command` declares what can be done and how it is decided: its name and its properties, `DefineCourse` with a `courseId` and a `capacity`, then a body of steps that run from top to bottom:

- `require` states a condition that has to hold. If it does not, the command is rejected with the message after `else reject`, and no Event is appended
- `emit` appends an Event. Each of its properties is taken from the command, a read or a literal. `{ courseId, capacity }` is short for `{ courseId: courseId, capacity: capacity }`

`CourseExists(courseId)` *reads* the projection: it gives a value for each of the projection's Tags, in parentheses, here the course of the command. A read can be written wherever a value is expected.

### Scenarios

```dcb-fragment
scenarios {
  scenario "Define course with existing id" {
    given CourseDefined { courseId: "c1" }
    when DefineCourse { courseId: "c1" }
    then rejected "Course already exists"
  }
}
```

The scenarios of a command sit in one `scenarios` group at its end. Each one states the Events already appended (`given`), the command that is handled (`when`), and `then` the Events it appends, `nothing`, or the message it was rejected with. Each keyword is said once, further Events continue with `and`.

A scenario only gives the properties its outcome depends on. The capacity makes no difference for a duplicate id, so the scenario leaves it out. Tags are always given. If the model reads a property that was left out, the scenario fails and names it, so a scenario also documents what a decision depends on.

The scenarios are not just documentation: the build of this website fails if one of them does not hold.

### Adding a command

The next step adds a command to change the capacity of a course. `CourseCapacity` shows a projection that takes its value from the Events:

```dcb id="notation_02" extends="notation_01"
event CourseCapacityChanged { tag courseId: CourseId, newCapacity: integer }

projection CourseCapacity (tag courseId: CourseId): integer = 0 {
  on CourseDefined => set event.data.capacity
  on CourseCapacityChanged => set event.data.newCapacity
}

command ChangeCourseCapacity(courseId: CourseId, newCapacity: integer) {
  require CourseExists(courseId) is true
    else reject "Course does not exist"
  require CourseCapacity(courseId) != newCapacity
    else reject "Capacity is unchanged"

  emit CourseCapacityChanged { courseId, newCapacity }

  scenarios {
    scenario "Change capacity of a non-existing course" {
      when ChangeCourseCapacity { courseId: "c0", newCapacity: 15 }
      then rejected "Course does not exist"
    }
    scenario "Change capacity of a course to a new value" {
      given CourseDefined { courseId: "c1", capacity: 12 }
      when ChangeCourseCapacity { courseId: "c1", newCapacity: 15 }
      then CourseCapacityChanged { courseId: "c1", newCapacity: 15 }
    }
  }
}
```

!!! tip

    The highlighted lines are the ones that changed compared to the previous step. ":material-play-box-outline: Open in Playground" opens the complete model in the [DCB Playground](/playground/), where it can be edited and run.

### Constraints across entities

The last basic step adds the command that is the reason this example exists: a student subscribes to a course, as long as the course is not full and the student is not subscribed to more than five courses:

```dcb id="notation_03" extends="notation_02"
tag type StudentId = string

event StudentSubscribedToCourse { tag courseId: CourseId, tag studentId: StudentId }

projection CourseSubscriptionCount (tag courseId: CourseId): integer = 0 {
  on StudentSubscribedToCourse => increment 1
}

projection StudentCourseIds (tag studentId: StudentId): CourseId[] = [] {
  on StudentSubscribedToCourse => append event.data.courseId
}

command SubscribeStudentToCourse(courseId: CourseId, studentId: StudentId) {
  alias studentCourseIds = StudentCourseIds(studentId)

  require CourseExists(courseId) is true
    else reject "Course does not exist"
  require CourseSubscriptionCount(courseId) < CourseCapacity(courseId)
    else reject "Course is full"
  require studentCourseIds not contains courseId
    else reject "Student is already subscribed"
  require count(studentCourseIds) < 5
    else reject "Student is subscribed to too many courses"

  emit StudentSubscribedToCourse { courseId, studentId }

  scenarios {
    scenario "Subscribe student to fully booked course" {
      given CourseDefined { courseId: "c1", capacity: 1 }
      and StudentSubscribedToCourse { courseId: "c1", studentId: "s1" }
      when SubscribeStudentToCourse { courseId: "c1", studentId: "s2" }
      then rejected "Course is full"
    }
    scenario "Subscribe student to the same course twice" {
      given CourseDefined { courseId: "c1", capacity: 10 }
      and StudentSubscribedToCourse { courseId: "c1", studentId: "s1" }
      when SubscribeStudentToCourse { courseId: "c1", studentId: "s1" }
      then rejected "Student is already subscribed"
    }
    scenario "Subscribe student to course with capacity" {
      given CourseDefined { courseId: "c1", capacity: 10 }
      when SubscribeStudentToCourse { courseId: "c1", studentId: "s1" }
      then StudentSubscribedToCourse { courseId: "c1", studentId: "s1" }
    }
  }
}
```

`StudentSubscribedToCourse` marks two properties as Tags, so it is tagged with both, the course *and* the student. Conditions can compare two reads (`CourseSubscriptionCount(courseId) < CourseCapacity(courseId)`), test lists (`not contains`, `count(…)`) and more, see [conditions](reference.md#require) in the reference.

`alias` gives a read a name, here because two conditions use it. It does not read anything at that line: a read is part of the command wherever it is written, and the same read written twice is read once.

## From notation to DCB

A command's reads are all it takes to derive its consistency boundary. Each read contributes one [Query Item](../specification.md#query-item): the Event types the projection handles, with the Tags it is read for. The "Consistency boundary" tab of the last example shows this for every command, for `SubscribeStudentToCourse`:

| Read | Event Types | Tags |
|---|---|---|
| `CourseExists(courseId)` | `CourseDefined` | `CourseId:{courseId}` |
| `CourseSubscriptionCount(courseId)` | `StudentSubscribedToCourse` | `CourseId:{courseId}` |
| `CourseCapacity(courseId)` | `CourseDefined`, `CourseCapacityChanged` | `CourseId:{courseId}` |
| `studentCourseIds` | `StudentSubscribedToCourse` | `StudentId:{studentId}` |

The command reads the Events matching this Query, decides, and appends its Event with an [Append Condition](../specification.md#append-condition) that fails if an Event matching the same Query was appended in the meantime.

That is exactly the right boundary, and it was not written down anywhere:

- a concurrent subscription to the same course, or by the same student, makes the append fail, since `StudentSubscribedToCourse` is tagged with both
- so does a concurrent change of the course's capacity, because the command read `CourseCapacity(courseId)`
- subscriptions to other courses by other students don't interfere at all

Adding a condition to a command, or removing one, changes its boundary accordingly. Since the boundary is derived, it cannot become outdated.

## Advanced features

The rest of this page covers features that are not needed to read most examples. Each section shows only the declarations it is about. The complete model, with everything combined, is at [the end](#the-complete-model).

### Fan-out reads <span class="dcb-badge">advanced</span> { #fan-out-reads data-toc-label="Fan-out reads" }

A projection can be read for a whole list of values at once, with `each` in front of the list:

```dcb-fragment
require ProductExists(each items.productId) is true
  else reject "Product does not exist"
```

The read is one read per element, and a condition over it has to hold for every element. The Query contains one Query Item per element, too.
A `require` like this one rejects the command if a single product does not exist. To treat the elements differently, or to combine several conditions per element, use a [loop](#loops).

An Event can be tagged with every element of a list in the same way: `event ProductsOrdered { items: Item[] tag each productId }`.

### Derived projections <span class="dcb-badge">advanced</span> { #derived-projections data-toc-label="Derived projections" }

A projection can also be *derived*: one value worked out from other projections, without handlers or an initial value of its own. It either computes a number or compares two values:

```dcb id="notation_derived" extends="notation_03" hidden="true"
derived projection CourseSeatsLeft (tag courseId: CourseId): integer {
  CourseCapacity(courseId) - CourseSubscriptionCount(courseId)
}

derived projection CourseIsFull (tag courseId: CourseId): boolean {
  CourseSubscriptionCount(courseId) >= CourseCapacity(courseId)
}
```

```dcb excerpt="notation_derived" show="projection CourseSeatsLeft, projection CourseIsFull"
```

A computation is one of `+`, `-`, `*`, `min(a, b)` and `max(a, b)` over two projections or numbers, or a single [collection function](#open-reads). A longer expression is a chain of derived projections, each with a name of its own. A comparison is written like a [`require`](reference.md#require) and is always a `boolean`.

A derived projection declares its Tags like any projection and passes them on to the projections it reads. Reading it reads its operands, each by its own Tags: a command that reads `CourseSeatsLeft(courseId)` has `CourseDefined`, `CourseCapacityChanged` and `StudentSubscribedToCourse` in its Query.

A derived projection can also take *arguments*: parameters without `tag`, which a read gives after the Tags. The expression compares or computes with them by name, so the request can be part of the decision:

```dcb id="notation_derived_arguments" extends="notation_derived" hidden="true"
derived projection CourseHasSeatsFor (tag courseId: CourseId, seats: integer): boolean {
  CourseSeatsLeft(courseId) >= seats
}
```

```dcb excerpt="notation_derived_arguments" show="projection CourseHasSeatsFor"
```

`CourseHasSeatsFor(courseId, 3)` reads the same Events as `CourseSeatsLeft(courseId)`: an argument narrows nothing.

### Numbering <span class="dcb-badge">advanced</span> { #numbering data-toc-label="Numbering" }

Instead of the client choosing a course id, the model can number courses itself. `successor(…)` is the value following another one (`c1` → `c2`, `inv-009` → `inv-010`), and an `untagged` projection sees all Events of its types:

```dcb id="notation_numbering" extends="notation_03" removes="command DefineCourse" hidden="true"
untagged projection CourseNumbering: CourseId = "c1" {
  on CourseDefined => set successor(event.data.courseId)
}

command DefineCourse(capacity: integer) {
  emit CourseDefined { courseId: CourseNumbering(), capacity }

  scenarios {
    scenario "Define the second course" {
      given CourseDefined { courseId: "c1", capacity: 10 }
      when DefineCourse { capacity: 15 }
      then CourseDefined { courseId: "c2", capacity: 15 }
    }
  }
}
```

```dcb excerpt="notation_numbering" show="projection CourseNumbering, command DefineCourse"
```

An untagged projection has no Tags to read it for, so its read is `CourseNumbering()`. It is written right where its value is needed, in the Event.

The [invoice number](../examples/invoice-number.md) example uses this to create a gapless sequence.

### Types with constraints, enums and records <span class="dcb-badge">advanced</span> { #constrained-types data-toc-label="Constrained types, enums, records" }

Besides tag types, a model can declare types that constrain a value, enums and records:

```dcb id="notation_types" extends="notation_derived" hidden="true"
type Capacity = integer { minimum: 1 }

enum CourseStatus { NonExistent, Existent, Archived }

record PersonName { given: string, family: string, title?: string }

event StudentRegistered { tag studentId: StudentId, name: PersonName, email?: string }

projection StudentExists (tag studentId: StudentId): boolean = false {
  on StudentRegistered => set true
}

command RegisterStudent(studentId: StudentId, name: PersonName, email?: string) {
  require StudentExists(studentId) is false
    else reject "Student is already registered"

  emit StudentRegistered { studentId, name, email }

  scenarios {
    scenario "Register student without email" {
      when RegisterStudent { studentId: "s1", name: { given: "Ada", family: "Lovelace" }, email: null }
      then StudentRegistered { studentId: "s1", name: { given: "Ada", family: "Lovelace" }, email: null }
    }
    scenario "Register student twice" {
      given StudentRegistered { studentId: "s1" }
      when RegisterStudent { studentId: "s1" }
      then rejected "Student is already registered"
    }
  }
}
```

```dcb excerpt="notation_types" show="type Capacity, enum CourseStatus, record PersonName, event StudentRegistered"
```

The constraints after a type are JSON Schema keywords. An enum's members are strings, written without quotes wherever the type is known. A record has fields, but no identity of its own. A projection can hold a record, too, if every handler replaces it as a whole: `set event.data.name` or `set { given: …, family: … }`. A read then gives a single field with `StudentName(studentId).family`.

### Groups <span class="dcb-badge">advanced</span> { #groups data-toc-label="Groups" }

The commands above read four projections, three of them about the same course. A *group* gives projections that share a Tag a common name:

```dcb id="notation_04" extends="notation_types" removes="projection CourseExists, projection CourseCapacity, projection CourseSubscriptionCount, projection CourseSeatsLeft, projection CourseIsFull, projection StudentCourseIds, projection StudentExists" hidden="true"
group Course (tag courseId: CourseId) {
  projection exists: boolean = false {
    on CourseDefined => set true
  }

  projection capacity: integer = 0 {
    on CourseDefined => set event.data.capacity
    on CourseCapacityChanged => set event.data.newCapacity
  }

  projection subscriptionCount: integer = 0 {
    on StudentSubscribedToCourse => increment 1
  }

  derived projection seatsLeft: integer {
    capacity - subscriptionCount
  }
}

group Student (tag studentId: StudentId) {
  projection exists: boolean = false {
    on StudentRegistered => set true
  }

  projection courseIds: CourseId[] = [] {
    on StudentSubscribedToCourse => append event.data.courseId
  }
}

command DefineCourse(courseId: CourseId, capacity: integer) {
  require Course(courseId).exists is false
    else reject "Course already exists"

  emit CourseDefined { courseId, capacity }
}

command ChangeCourseCapacity(courseId: CourseId, newCapacity: integer) {
  alias course = Course(courseId)

  require course.exists is true
    else reject "Course does not exist"
  require course.capacity != newCapacity
    else reject "Capacity is unchanged"

  emit CourseCapacityChanged { courseId, newCapacity }
}

command RegisterStudent(studentId: StudentId, name: PersonName, email?: string) {
  require Student(studentId).exists is false
    else reject "Student is already registered"

  emit StudentRegistered { studentId, name, email }
}

command SubscribeStudentToCourse(courseId: CourseId, studentId: StudentId) {
  alias course = Course(courseId)
  alias student = Student(studentId)

  require course.exists is true
    else reject "Course does not exist"
  require course.seatsLeft > 0
    else reject "Course is full"
  require student.courseIds not contains courseId
    else reject "Student is already subscribed"
  require count(student.courseIds) < 5
    else reject "Student is subscribed to too many courses"

  emit StudentSubscribedToCourse { courseId, studentId }
}
```

```dcb excerpt="notation_04" show="group Course"
```

The projections are declared inside the group, with a name in lower case and without Tags of their own: the Tag of the group is theirs. A derived projection reads the others by their name.

Outside of the group, a projection is read through it: `Course(courseId).capacity`. A command that reads several of them can give the group a name with `alias`:

```dcb excerpt="notation_04" show="command SubscribeStudentToCourse"
```

!!! info "A group is not a consistency boundary"

    It is tempting to read `alias course = Course(courseId)` as "load the course", like an Aggregate. That is not what happens: a group is not stored and has no boundary of its own. A command's Query contains only the Events of the projections it *uses*. `ChangeCourseCapacity` uses `course.exists` and `course.capacity`, so a concurrent subscription to the course does not affect it, although `subscriptionCount` belongs to the same group.

    The Query of each command selects exactly the same Events as in the previous steps. The only difference is that the Query Items for the same course are combined into one, see the "Consistency boundary" tab of the [complete model](#the-complete-model).

Groups are optional. Everything they do can be written with plain projections, as in the basics. A projection with several Tags, or an `untagged` one, can't be part of a group.

### Lifecycles <span class="dcb-badge">advanced</span> { #lifecycles data-toc-label="Lifecycles" }

A projection that holds the state something is in, like a course that is defined and then archived, needs no special syntax. It is a projection of an [enum](#constrained-types):

```dcb id="notation_05" extends="notation_04" hidden="true"
event CourseArchived { tag courseId: CourseId }

group Course (tag courseId: CourseId) {
  projection status: CourseStatus = NonExistent {
    on CourseDefined => set Existent
    on CourseArchived => set Archived
  }

  projection capacity: integer = 0 {
    on CourseDefined => set event.data.capacity
    on CourseCapacityChanged => set event.data.newCapacity
  }

  projection subscriptionCount: integer = 0 {
    on StudentSubscribedToCourse => increment 1
  }

  derived projection seatsLeft: integer {
    capacity - subscriptionCount
  }
}

command DefineCourse(courseId: CourseId, capacity: integer) {
  require Course(courseId).status == NonExistent
    else reject "Course already exists"

  emit CourseDefined { courseId, capacity }
}

command ChangeCourseCapacity(courseId: CourseId, newCapacity: integer) {
  alias course = Course(courseId)

  require course.status == Existent
    else reject "Course is not active"
  require course.capacity != newCapacity
    else reject "Capacity is unchanged"

  emit CourseCapacityChanged { courseId, newCapacity }

  scenarios {
    scenario "Change capacity of a non-existing course" {
      when ChangeCourseCapacity { courseId: "c0", newCapacity: 15 }
      then rejected "Course is not active"
    }
  }
}

command ArchiveCourse(courseId: CourseId) {
  require Course(courseId).status == Existent
    else reject "Course is not active"

  emit CourseArchived { courseId }

  scenarios {
    scenario "Archive an archived course" {
      given CourseDefined { courseId: "c1" }
      and CourseArchived { courseId: "c1" }
      when ArchiveCourse { courseId: "c1" }
      then rejected "Course is not active"
    }
  }
}

command SubscribeStudentToCourse(courseId: CourseId, studentId: StudentId) {
  alias course = Course(courseId)
  alias student = Student(studentId)

  require course.status == Existent
    else reject "Course is not active"
  require course.seatsLeft > 0
    else reject "Course is full"
  require student.courseIds not contains courseId
    else reject "Student is already subscribed"
  require count(student.courseIds) < 5
    else reject "Student is subscribed to too many courses"

  emit StudentSubscribedToCourse { courseId, studentId }
}
```

```dcb excerpt="notation_05" show="enum CourseStatus, projection Course.status, command ArchiveCourse"
```

The DCB Playground draws the state machine of such a projection in its "Lifecycle" tab: which Event leads to which state, and which conditions guard each move. It works this out from the handlers and the commands, there is nothing to declare. The [bike rental](../examples/bike-rental.md) example is built around a lifecycle.

### Branches <span class="dcb-badge">advanced</span> { #branches data-toc-label="Branches" }

A command can append different Events depending on the state it read. Instead of rejecting a subscription to a full course, it can put the student on a waiting list:

```dcb id="notation_06" extends="notation_05" hidden="true"
tag type ReservationId = string

record SeatReservation { seats: integer, expiresAt: datetime }

event CoursePrerequisiteAdded { tag courseId: CourseId, tag requiredCourseId: CourseId }
event CourseRescheduled { tag courseId: CourseId, slots: string[] }
event StudentWaitlistedForCourse { tag courseId: CourseId, tag studentId: StudentId }
event StudentUnsubscribedFromCourse { tag courseId: CourseId, tag studentId: StudentId }
event SeatsReserved { tag courseId: CourseId, tag reservationId: ReservationId, seats: integer, expiresAt: datetime }
event SeatReservationCancelled { tag courseId: CourseId, tag reservationId: ReservationId }

group Course (tag courseId: CourseId) {
  projection status: CourseStatus = NonExistent {
    on CourseDefined => set Existent
    on CourseArchived => set Archived
  }

  projection capacity: integer = 0 {
    on CourseDefined => set event.data.capacity
    on CourseCapacityChanged => set event.data.newCapacity
  }

  projection subscriptionCount: integer = 0 {
    on StudentSubscribedToCourse => increment 1
    on StudentUnsubscribedFromCourse => decrement 1
  }

  projection studentIds: StudentId[] = [] {
    on StudentSubscribedToCourse => append event.data.studentId
    on StudentUnsubscribedFromCourse => remove event.data.studentId
  }

  projection prerequisiteIds: CourseId[] = [] {
    on CoursePrerequisiteAdded {
      if event.data.courseId == courseId => append event.data.requiredCourseId
    }
  }

  projection slots: string[] = [] {
    on CourseRescheduled => set event.data.slots
  }

  derived projection seatsLeft: integer {
    capacity - subscriptionCount
  }
}

group Student (tag studentId: StudentId) {
  projection exists: boolean = false {
    on StudentRegistered => set true
  }

  projection courseIds: CourseId[] = [] {
    on StudentSubscribedToCourse => append event.data.courseId
    on StudentUnsubscribedFromCourse => remove event.data.courseId
  }
}

projection CourseSeatReservation (tag courseId: CourseId, tag reservationId: ReservationId): SeatReservation = null {
  on SeatsReserved => set { seats: event.data.seats, expiresAt: event.data.expiresAt }
  on SeatReservationCancelled => set null
}

command SubscribeStudentToCourse(courseId: CourseId, studentId: StudentId, now: datetime) {
  alias course = Course(courseId)
  alias student = Student(studentId)

  require course.status == Existent
    else reject "Course is not active"
  require student.courseIds not contains courseId
    else reject "Student is already subscribed"
  require count(student.courseIds) < 5
    else reject "Student is subscribed to too many courses"

  if course.seatsLeft > sum(CourseSeatReservation(courseId, *).seats where value.expiresAt > now) => emit StudentSubscribedToCourse { courseId, studentId }
  else => emit StudentWaitlistedForCourse { courseId, studentId }

  scenarios {
    scenario "Subscribe student to fully booked course" {
      given CourseDefined { courseId: "c1", capacity: 1 }
      and StudentSubscribedToCourse { courseId: "c1", studentId: "s1" }
      when SubscribeStudentToCourse { courseId: "c1", studentId: "s2", now: "2026-01-01T12:00:00Z" }
      then StudentWaitlistedForCourse { courseId: "c1", studentId: "s2" }
    }
    scenario "Subscribe student to course with capacity" {
      given CourseDefined { courseId: "c1", capacity: 10 }
      when SubscribeStudentToCourse { courseId: "c1", studentId: "s1", now: "2026-01-01T12:00:00Z" }
      then StudentSubscribedToCourse { courseId: "c1", studentId: "s1" }
    }
    scenario "Subscribe student while the last seat is reserved" {
      given CourseDefined { courseId: "c1", capacity: 1 }
      and SeatsReserved { courseId: "c1", reservationId: "r1", seats: 1, expiresAt: "2026-01-01T12:15:00Z" }
      when SubscribeStudentToCourse { courseId: "c1", studentId: "s1", now: "2026-01-01T12:00:00Z" }
      then StudentWaitlistedForCourse { courseId: "c1", studentId: "s1" }
    }
  }
}

command AddCoursePrerequisite(courseId: CourseId, requiredCourseId: CourseId) {
  require courseId != requiredCourseId
    else reject "Course can't require itself"
  require Course(courseId).status == Existent and Course(requiredCourseId).status == Existent
    else reject "Course is not active"
  require Course(courseId).prerequisiteIds not contains requiredCourseId
    else reject "Course is already required"

  emit CoursePrerequisiteAdded { courseId, requiredCourseId }

  scenarios {
    scenario "Require another course" {
      given CourseDefined { courseId: "c1" }
      and CourseDefined { courseId: "c2" }
      and CoursePrerequisiteAdded { courseId: "c2", requiredCourseId: "c1" }
      when AddCoursePrerequisite { courseId: "c1", requiredCourseId: "c2" }
      then CoursePrerequisiteAdded { courseId: "c1", requiredCourseId: "c2" }
    }
    scenario "Require the same course twice" {
      given CourseDefined { courseId: "c1" }
      and CourseDefined { courseId: "c2" }
      and CoursePrerequisiteAdded { courseId: "c1", requiredCourseId: "c2" }
      when AddCoursePrerequisite { courseId: "c1", requiredCourseId: "c2" }
      then rejected "Course is already required"
    }
  }
}

command ReserveSeats(courseId: CourseId, reservationId: ReservationId, seats: integer, now: datetime) {
  alias course = Course(courseId)

  require course.status == Existent
    else reject "Course is not active"
  require course.seatsLeft - sum(CourseSeatReservation(courseId, *).seats where value.expiresAt > now) >= seats
    else reject "Not enough seats left"

  emit SeatsReserved { courseId, reservationId, seats, expiresAt: now + 15m }

  scenarios {
    scenario "Reserve seats" {
      given CourseDefined { courseId: "c1", capacity: 10 }
      when ReserveSeats { courseId: "c1", reservationId: "r1", seats: 3, now: "2026-01-01T12:00:00Z" }
      then SeatsReserved { courseId: "c1", reservationId: "r1", seats: 3, expiresAt: "2026-01-01T12:15:00Z" }
    }
    scenario "Reserve seats that are reserved" {
      given CourseDefined { courseId: "c1", capacity: 10 }
      and SeatsReserved { courseId: "c1", reservationId: "r1", seats: 8, expiresAt: "2026-01-01T12:15:00Z" }
      when ReserveSeats { courseId: "c1", reservationId: "r2", seats: 3, now: "2026-01-01T12:05:00Z" }
      then rejected "Not enough seats left"
    }
    scenario "Reserve seats of an expired reservation" {
      given CourseDefined { courseId: "c1", capacity: 10 }
      and SeatsReserved { courseId: "c1", reservationId: "r1", seats: 8, expiresAt: "2026-01-01T12:15:00Z" }
      when ReserveSeats { courseId: "c1", reservationId: "r2", seats: 3, now: "2026-01-01T12:20:00Z" }
      then SeatsReserved { courseId: "c1", reservationId: "r2", seats: 3, expiresAt: "2026-01-01T12:35:00Z" }
    }
  }
}

command CancelSeatReservation(courseId: CourseId, reservationId: ReservationId) {
  require CourseSeatReservation(courseId, reservationId) is not empty
    else reject "Reservation does not exist"

  emit SeatReservationCancelled { courseId, reservationId }

  scenarios {
    scenario "Cancel a reservation" {
      given SeatsReserved { courseId: "c1", reservationId: "r1", seats: 3, expiresAt: "2026-01-01T12:15:00Z" }
      when CancelSeatReservation { courseId: "c1", reservationId: "r1" }
      then SeatReservationCancelled { courseId: "c1", reservationId: "r1" }
    }
  }
}

command ArchiveCourse(courseId: CourseId) {
  alias course = Course(courseId)

  require course.status == Existent
    else reject "Course is not active"

  for each studentId in course.studentIds => emit StudentUnsubscribedFromCourse { courseId, studentId }
  emit CourseArchived { courseId }

  scenarios {
    scenario "Archive a course with students" {
      given CourseDefined { courseId: "c1" }
      and StudentSubscribedToCourse { courseId: "c1", studentId: "s1" }
      and StudentSubscribedToCourse { courseId: "c1", studentId: "s2" }
      when ArchiveCourse { courseId: "c1" }
      then StudentUnsubscribedFromCourse { courseId: "c1", studentId: "s1" }
      and StudentUnsubscribedFromCourse { courseId: "c1", studentId: "s2" }
      and CourseArchived { courseId: "c1" }
    }
  }
}

command RescheduleCourse(courseId: CourseId, slots: string[]) {
  alias course = Course(courseId)
  alias students = Student(each course.studentIds)

  require course.status == Existent
    else reject "Course is not active"

  for each otherId in students.courseIds {
    if otherId != courseId and Course(otherId).slots containsAny slots => reject "Slots clash with a subscriber's other course"
  }

  emit CourseRescheduled { courseId, slots }

  scenarios {
    scenario "Reschedule a course into a slot of another course of a student" {
      given CourseDefined { courseId: "c1" }
      and CourseRescheduled { courseId: "c2", slots: ["mon-9"] }
      and StudentSubscribedToCourse { courseId: "c1", studentId: "s1" }
      and StudentSubscribedToCourse { courseId: "c2", studentId: "s1" }
      when RescheduleCourse { courseId: "c1", slots: ["mon-9", "tue-9"] }
      then rejected "Slots clash with a subscriber's other course"
    }
    scenario "Reschedule a course into one of its own slots" {
      given CourseDefined { courseId: "c1" }
      and CourseRescheduled { courseId: "c1", slots: ["mon-9"] }
      and StudentSubscribedToCourse { courseId: "c1", studentId: "s1" }
      when RescheduleCourse { courseId: "c1", slots: ["mon-9", "tue-9"] }
      then CourseRescheduled { courseId: "c1", slots: ["mon-9", "tue-9"] }
    }
  }
}
```

```dcb-fragment
if course.seatsLeft > 0 => emit StudentSubscribedToCourse { courseId, studentId }
else => emit StudentWaitlistedForCourse { courseId, studentId }
```

An `if` runs what follows the `=>` if its condition holds. That is a single `emit` or `reject "…"`, or a block of steps in curly brackets. `else if` and `else` continue a chain, of which only the first match runs. Separate `if`s are independent of each other.

Conditions can be combined with `and` and `or`, in an `if` as well as in a `require`. `and` binds tighter, brackets group.

The steps of a command run from top to bottom. A rejection at any point rejects the whole command, otherwise all Events are appended atomically. If no step emits an Event, the command succeeds and nothing is appended.

A read is only made once a step needs it, so a read inside a branch that doesn't run is not made. That allows to read by an optional property: `if tutorId is not empty => { … }`. The "Consistency boundary" tab shows all reads a command could make. The Append Condition of a single run contains only the ones that were actually made.

### Conditional handlers <span class="dcb-badge">advanced</span> { #conditional-handlers data-toc-label="Conditional handlers" }

A handler can branch, too. This is needed when an Event has two Tags of the same type, like a course and another course it requires:

```dcb excerpt="notation_06" show="event CoursePrerequisiteAdded, projection Course.prerequisiteIds"
```

The Event is tagged with both courses, so the projection sees it for each of them. The condition tells which side the projection is on: only the course that _has_ the prerequisite adds it to its list. The [unique username](../examples/unique-username.md#feature-3-allow-changing-of-usernames) example uses this to release the old username and claim the new one with a single Event.

A condition compares a property of the Event with a Tag of the projection or a literal, with `==` or `!=`, combined with `and` and `or`. It can't read other projections or the current value. Each branch has one operation.

!!! note

    A condition filters what the projection does with an Event, not which Events are read. The Query contains the same Query Item as without the condition.

### Open reads <span class="dcb-badge">advanced</span> { #open-reads data-toc-label="Open reads" }

A projection with several Tags holds one value for each combination of them. The following one holds the seats that were reserved in a course, per reservation:

```dcb excerpt="notation_06" show="record SeatReservation, projection CourseSeatReservation"
```

A `*` leaves one of the Tags open. `CourseSeatReservation(courseId, *)` stands for _all_ reservations of the course, and a *collection function* turns them into a single value:

```dcb excerpt="notation_06" show="command ReserveSeats"
```

| Function | Value |
|---|---|
| `count(P(x, *))` | the number of instances |
| `sum(…)`, `min(…)`, `max(…)`, `average(…)` | computed from the values, or from a field of a [record](#constrained-types): `sum(P(x, *).seats)` |
| `any(…)`, `all(…)` | whether the condition after `where` holds for at least one, or for every instance |
| `list(P(x, *))` | the values of the open Tag, as a list: here, the ids of the reservations |

`where` filters the instances by their `value`. It can use the properties of the command and aliases, but not read other projections.

An instance only counts if its value differs from the initial one. That is why `CourseSeatReservation` starts with `null` and `SeatReservationCancelled` sets it back to `null`: a cancelled reservation is gone.

The Query Item contains only the Tags that were given. `ReserveSeats` reads the reservations of this course, so any other reservation of the course makes its append fail, while reservations of other courses don't. A `where` does not narrow the Query.

### Time <span class="dcb-badge">advanced</span> { #time data-toc-label="Time" }

The notation has no clock, and Events have no recording time a projection could read. Time is data: a command that depends on the current time takes it as a property, by convention `now: datetime`, and an Event stores the times that matter later. That keeps decisions deterministic and scenarios simple.

There are two types for that:

| Type | Example | Meaning |
|---|---|---|
| `datetime` | `"2026-01-01T12:00:00Z"` | a point in time, in the format of RFC 3339. The offset (`Z`, `+02:00`) is required, and values are compared as the instant they stand for |
| `duration` | `30s`, `15m`, `24h`, `7d`, `1h30m` | a length of time, a day is always 24 hours |

A duration can be added to a `datetime` or subtracted from it. `ReserveSeats` above stores when a reservation expires (`expiresAt: now + 15m`) and ignores the ones that already have (`where value.expiresAt > now`). An expired reservation frees its seats without any further Event.

### Loops <span class="dcb-badge">advanced</span> { #loops data-toc-label="Loops" }

`for each` runs once per element of a list and can append an Event for each of them. Archiving a course also unsubscribes its students, in the same decision:

```dcb excerpt="notation_06" show="command ArchiveCourse"
```

The source of a loop is a list, or an [open read](#open-reads): `for each reservationId in CourseSeatReservation(courseId, *)`. Like an `if`, the body is a single `emit` or a block. In a block, the elements can be told apart with `if`, and a `reject` rejects the whole command. The [shopping cart](../examples/dynamic-product-price.md#feature-3-multiple-products-shopping-cart) example uses this to check the price of every product in an order.

A read that depends on the element is made once per element, and each of them adds a Query Item. Loops can't be nested.

!!! note

    A loop decides on the state _before_ the command. It doesn't see the Events emitted for previous elements, so if a list contains the same id twice, it is processed twice.

### Chained reads <span class="dcb-badge">advanced</span> { #chained-reads data-toc-label="Chained reads" }

A read can take its Tags from an earlier one. In the [library loans](../examples/library-loans.md) example, a loan is renewed by scanning the copy, so the command reads the copy's borrower first, and then whether _that_ member is suspended:

```dcb-fragment
alias borrowerId = CopyBorrowerId(copyId)

require MemberIsSuspended(borrowerId) is false
```

Both reads end up in the same Append Condition. See [chained reads](../topics/chained-reads.md) for what this requires from the Event Store client.

A chain can also read a list of instances. Rescheduling a course must not clash with the other courses of its students. The command reads the course, then every student subscribed to it, then every other course of those students:

```dcb excerpt="notation_06" show="command RescheduleCourse"
```

`students` stands for one student per element of `course.studentIds`, like any [fan-out read](#fan-out-reads), and `students.courseIds` for the courses of all of them.

The boundary is then as deep as the chain of reads: the Query contains one Query Item per instance read, so a student subscribing to yet another course in the meantime makes the append fail.

### Rejections in detail <span class="dcb-badge">advanced</span> { #rejections data-toc-label="Rejections in detail" }

A rejection is identified by its message, not by the condition. Several conditions may share one message, and they are then one outcome:

```dcb-fragment
require CourseStatus(courseId) != NonExistent
  else reject "Course is not available"
require CourseStatus(courseId) != Archived
  else reject "Course is not available"
```

The messages of a command are the complete set of reasons it can be rejected for, and the DCB Playground lists them for each command. A message is static text, one line, by convention in sentence case without a full stop.

A scenario that expects a rejection states the message and nothing else. Which condition rejected the command, and the values it read, are not part of the outcome: conditions sharing a message are interchangeable, and a projection that stores its state differently still rejects for the same reason. The DCB Playground shows both when a scenario is opened.

### Annotations and notes <span class="dcb-badge">advanced</span> { #annotations data-toc-label="Annotations and notes" }

Annotations stand on the lines before a definition. Most of them change how the DCB Playground presents it, not what it means:

```dcb-fragment
@feature("Course management")
@icon("🗄️")
command ArchiveCourse(courseId: CourseId) { … }

@icon("🗄️")
event CourseArchived { tag courseId: CourseId }

@tagSchema("{type}={value}")
tag type CourseId = string
```

`@icon` and `@feature` are for the playground's pages only: the symbol a command, an Event or a group is shown with, and the feature group a command is listed under. `@tagSchema` changes how a Tag of that type is written, `CourseId:c1` by default.

Others document what the model itself can't express:

```dcb-fragment
/// Recorded by the first version of the course catalog.
@deprecated
event CourseImported { tag courseId: CourseId }

@sensitive
tag type EmailAddress = string { pattern: "^[^A-Z]*$" }

@external("The billing service confirmed that the student has no open invoices")
@assumption("A student may subscribe before being registered")
@unresolved("Do waitlisted students move up automatically?")
command SubscribeStudentToCourse(courseId: CourseId, studentId: StudentId) { … }
```

A line starting with `///` is a description and is stored with the model, unlike a comment with `//`. The [reference](reference.md#notes) explains the others.

A rule that depends on data outside of the Events, like a block list or the permissions of the user, is not part of the model. The application checks it _before_ it handles the command, and `@external` says so.

### When the notation can't express something <span class="dcb-badge">advanced</span> { #json-fallback data-toc-label="JSON fallback" }

The DCB Playground can store a few things the notation has no spelling for (yet). Instead of dropping them, it writes such a definition as its JSON, with a comment explaining why:

```dcb-fragment
// Written as JSON: …
command Foo json { … }
```

Examples on this website never contain JSON definitions, the build fails if one would be needed.

### The complete model { data-toc-label="The complete model" }

All features above combined, except the numbering, which replaces how courses are defined, and the arguments of a derived projection:

```dcb id="notation_complete" extends="notation_06"
model "Courses (complete)"
```

## Changes in version 11 { #changes-in-version-11 }

Version 11.0 replaced the features that were marked as experimental before. A text that still uses one of them is refused with a message that names it:

| Until version 10 | Since version 11 |
|---|---|
| `entity Course (…) { capacity = CourseCapacity }` | a [group](#groups), which contains its projections |
| `lifecycle status` | nothing to declare, see [lifecycles](#lifecycles) |
| `emit … when <condition>` | [`if <condition> => emit …`](#branches) |
| `scripted projection` | [conditional handlers](#conditional-handlers), [open reads](#open-reads) with collection functions, or a [derived projection](#derived-projections). The notation no longer contains code |
| optional reads, `alias tutor? = …` | a read inside of [`if tutorId is not empty => { … }`](#branches) |
| `… excluding courseId` | a condition in a [loop](#loops) |
| `currentValue` | `successor(event.data.…)`, see [numbering](#numbering) |

`or`, [loops](#loops), [`datetime` and `duration`](#time), [notes](#annotations) and scenarios that leave out irrelevant properties are new.

A model exported as JSON from an older version can still be imported into the DCB Playground. It converts entities to groups, but refuses a model with scripted projections or `currentValue`, and leaves out commands that use `emit … when` or optional reads.

## Prior art

The DCB notation is not the first language for event-sourced models, and it borrows from two of them.

**heklang** [:octicons-link-external-16:](https://git.tqwewe.com/tephra/heklang){:target="_blank" .small} is a total language for event-sourced application logic and, like this notation, built around DCB: the Events a command folded are the condition its append is checked against.

- *Borrowed:* `emit Event { field, other: value }` including the shorthand for fields named like the command's properties, and `on Event => …` for the handlers of a fold.
- *Different:* heklang folds Events *inline*, inside the command that needs the result. The DCB notation declares every fold once, as a named projection, and commands read it by name. A projection that three commands read would otherwise have to be written three times, and the DCB Playground stores models that way, too.
- *Different:* a heklang fold arm is an expression (`=> state + 1`). The notation only allows a fixed set of operations (`set`, `increment`, `append`, …), because the playground analyses them, e.g. to draw a lifecycle from the Events that move it. Arithmetic between values belongs in a command or a [derived projection](#derived-projections).

**Weltenwanderer** [:octicons-link-external-16:](https://www.weltenwanderer.dev/){:target="_blank" .small} is a specification language for domain models that compiles to verified TypeScript, organised around *deciders*: a state, the commands decided on it, and the Events that evolve it.

- *Borrowed:* `require … else reject "…"` for a condition and the message the command is rejected with, required in both languages, `type X = string`, and `X[]` for lists.
- *Different:* a decider groups commands around one state, which is what an Aggregate does. The DCB notation deliberately has no such grouping: a [group](#groups) only names projections, and each command's boundary is derived from what it reads, not from what it belongs to.

Both use `@annotation(…)` for metadata, as does the notation.

What is new is mostly what DCB requires: Tags marked on the Events (`tag courseId: CourseId`) and named by the projections that are kept by them, reads that give a value for each of those Tags (`CourseCapacity(courseId)`), and the derived "Consistency boundary".

The descriptions above reflect both languages as of October 2026.

## Try it

- Every example on this website has an ":material-play-box-outline: Open in Playground" button. The [:material-play-box-outline: DCB Playground](/playground/) shows a model as pages or as text, in the DCB notation. The text can be edited and applied, and its help links back to this page
- The [reference](reference.md) lists every keyword
- To write models from a coding agent, install the <span class="dcb-badge dcb-badge--experimental">experimental</span> [`dcb-notation` skill](https://github.com/dcb-events/dcb-playground/tree/main/skills/dcb-notation){:target="_blank"}. It writes and changes models in this notation, converts existing Event Sourcing apps to them or redesigns them to be simpler, and checks its results with the DCB Playground's own code: `npx skills add dcb-events/dcb-playground@dcb-notation`
- The [course subscriptions](../examples/course-subscriptions.md) example uses the same domain as this page
