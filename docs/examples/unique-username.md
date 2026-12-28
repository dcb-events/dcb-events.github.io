---
icon: fontawesome/solid/user
---

# Unique username example

Enforcing globally unique values is simple with strong consistency (thanks to tools like unique constraint indexes), but it becomes significantly more challenging with <dfn title="Consistency model that prioritizes availability and partition tolerance over immediate consistency">eventual consistency</dfn>.

## Challenge

The goal is an application that allows users to subscribe with a username that uniquely identifies them.

As a bonus, this example is extended by adding the following features:

- Allow usernames to be re-claimed when the account was closed (see disclaimer!)
- Allow users to change their username
- Only release unused usernames after a configurable delay

## Traditional approaches

There are a couple of common strategies to achieve global uniqueness in event-driven systems:

- **Eventual consistency**: Use a <dfn title="Representation of data tailored for specific read operations, often denormalized for performance">Read Model</dfn> to check for uniqueness and handle a duplication due to race conditions after the fact (e.g. by deactivating the account or changing the username)

     > :material-forward: This is of course a potential solution, with or without DCB, but it falls outside the scope of these examples

- **Dedicated storage**: Create a dedicated storage for allocated usernames and make the write side insert a record when the corresponding Event is recorded
    
      > :material-forward: This adds a source of error and potentially locked usernames unless Event and storage update can be done in a single transaction

- **Reservation Pattern:** Use the <dfn title="Design pattern used to temporarily hold or reserve a resource or state until the process is completed">Reservation Pattern</dfn> to lock a username and only continue if the locking succeeded

      > :material-forward: This works but adds quite a lot of complexity and additional Events and the need for <dfn title="Coordinates a sequence of local transactions across multiple services, ensuring data consistency through compensating actions in case of failure">Sagas</dfn> or multiple writes in a single request

## DCB approach

With DCB all Events that affect the unique constraint (the username in this example) can be tagged with the corresponding value (or a hash of it):

![unique username example](img/unique-username-01.png)

### Feature 1: Globally unique username

This example is the most simple one just checking whether a given username is claimed

```dcb id="unique_username_01"
model "Unique username"

@sensitive
tag type Username = string

event AccountRegistered { tag username: Username }

projection UsernameTaken (tag username: Username): boolean = false {
  on AccountRegistered => set true
}

command RegisterAccount(username: Username) {
  alias taken = UsernameTaken(username)

  require taken is false
    else reject "Username is already taken"

  emit AccountRegistered { username }

  scenarios {
    scenario "Register account with claimed username" {
      given AccountRegistered { username: "u1" }
      when RegisterAccount { username: "u1" }
      then rejected "Username is already taken"
    }

    scenario "Register account with unused username" {
      when RegisterAccount { username: "u1" }
      then AccountRegistered { username: "u1" }
    }
  }
}
```

!!! note

    A username is personal data, so it should not end up in the Event Store as a plain Tag like `Username:u1`. [`@sensitive`](../notation/reference.md#sensitive) says so in the model: a real implementation has to hash the value. And, more importantly, it has to normalize it before the command is handled, such that the usernames `jamesbond` and `JamesBond` are considered equal

### Feature 2: Release usernames

This example extends the previous one to show how a previously claimed username could be released when the corresponding account is closed

!!! warning "Disclaimer"
    It's most probably not a good idea to allow new users to take over the username of a closed account!
    Part 4 introduces a potential remedy, on its own this is merely an oversimplified example.

```dcb id="unique_username_02" extends="unique_username_01"
event AccountClosed { tag username: Username }

projection UsernameTaken (tag username: Username): boolean = false {
  on AccountRegistered => set true
  on AccountClosed => set false
}

command RegisterAccount(username: Username) {
  alias taken = UsernameTaken(username)

  require taken is false
    else reject "Username is already taken"

  emit AccountRegistered { username }

  scenarios {
    scenario "Register account with username of closed account" {
      given AccountRegistered { username: "u1" }
      and AccountClosed { username: "u1" }
      when RegisterAccount { username: "u1" }
      then AccountRegistered { username: "u1" }
    }
  }
}

command CloseAccount(username: Username) {
  require UsernameTaken(username) is true
    else reject "Username is not in use"

  emit AccountClosed { username }

  scenarios {
    scenario "Close account" {
      given AccountRegistered { username: "u1" }
      when CloseAccount { username: "u1" }
      then AccountClosed { username: "u1" }
    }

    scenario "Close an account that is already closed" {
      given AccountRegistered { username: "u1" }
      and AccountClosed { username: "u1" }
      when CloseAccount { username: "u1" }
      then rejected "Username is not in use"
    }
  }
}
```

### Feature 3: Allow changing of usernames

This example extends the previous one to show how the username of an active account could be changed.

The `UsernameChanged` Event affects two usernames, so it is tagged with both of them. The `UsernameTaken` projection sees it for the old _and_ for the new one, and a [conditional handler](../notation/index.md#conditional-handlers) tells them apart: the old username is released, the new one is claimed.

The `ChangeUsername` command reads that projection for both usernames, so a single decision covers both of them (see the "Consistency boundary" tab): if either username is claimed or released in the meantime, the change fails.

```dcb id="unique_username_03" extends="unique_username_02"
event UsernameChanged { tag oldUsername: Username, tag newUsername: Username }

projection UsernameTaken (tag username: Username): boolean = false {
  on AccountRegistered => set true
  on AccountClosed => set false
  on UsernameChanged {
    if event.data.newUsername == username => set true
    else if event.data.oldUsername == username => set false
  }
}

command RegisterAccount(username: Username) {
  alias taken = UsernameTaken(username)

  require taken is false
    else reject "Username is already taken"

  emit AccountRegistered { username }

  scenarios {
    scenario "Register account with a username that was previously used and then changed" {
      given AccountRegistered { username: "u1" }
      and UsernameChanged { oldUsername: "u1", newUsername: "u1changed" }
      when RegisterAccount { username: "u1" }
      then AccountRegistered { username: "u1" }
    }

    scenario "Register account with a username that another username was changed to" {
      given AccountRegistered { username: "u1" }
      and UsernameChanged { oldUsername: "u1", newUsername: "u1changed" }
      when RegisterAccount { username: "u1changed" }
      then rejected "Username is already taken"
    }
  }
}

command ChangeUsername(username: Username, newUsername: Username) {
  require UsernameTaken(username) is true
    else reject "Username is not in use"
  require UsernameTaken(newUsername) is false
    else reject "Username is already taken"

  emit UsernameChanged { oldUsername: username, newUsername }

  scenarios {
    scenario "Change username" {
      given AccountRegistered { username: "u1" }
      when ChangeUsername { username: "u1", newUsername: "u1changed" }
      then UsernameChanged { oldUsername: "u1", newUsername: "u1changed" }
    }

    scenario "Change username to a claimed username" {
      given AccountRegistered { username: "u1" }
      and AccountRegistered { username: "u2" }
      when ChangeUsername { username: "u1", newUsername: "u2" }
      then rejected "Username is already taken"
    }

    scenario "Change a username that is not in use" {
      when ChangeUsername { username: "u1", newUsername: "u1changed" }
      then rejected "Username is not in use"
    }
  }
}
```

### Feature 4: Username retention

In the previous examples a username that is no longer claimed, can be used _immediately_ again for new accounts.
This example extends the previous one to show how a username can be reserved for a configurable amount of time before it is released.

!!! note

    The decision depends on the current time, so it is passed in with the command (`now`), and the Events record when they happened in their payload (`closedAt`, `changedAt`). That keeps the decision model deterministic: it compares the two to determine the Event's age. See [time](../notation/index.md#time) in the notation guide.

The `UsernameReleasedAt` projection keeps the time a username was last released, and the derived projection `UsernameRetainedUntil` adds the retention period of three days (`3d`) to it. Both commands only accept a username that was never released or whose retention period has passed.

```dcb id="unique_username_04" extends="unique_username_03"
event AccountClosed { tag username: Username, closedAt: datetime }
event UsernameChanged { tag oldUsername: Username, tag newUsername: Username, changedAt: datetime }

projection UsernameReleasedAt (tag username: Username): datetime = null {
  on AccountClosed => set event.data.closedAt
  on UsernameChanged {
    if event.data.oldUsername == username => set event.data.changedAt
  }
}

derived projection UsernameRetainedUntil (tag username: Username): datetime {
  UsernameReleasedAt(username) + 3d
}

command RegisterAccount(username: Username, now: datetime) {
  require UsernameTaken(username) is false
    else reject "Username is already taken"
  require UsernameRetainedUntil(username) is empty or UsernameRetainedUntil(username) <= now
    else reject "Username is already taken"

  emit AccountRegistered { username }

  scenarios {
    scenario "Register account with username of closed account" {
      given AccountRegistered { username: "u1" }
      and AccountClosed { username: "u1", closedAt: "2026-01-01T12:00:00Z" }
      when RegisterAccount { username: "u1", now: "2026-01-10T12:00:00Z" }
      then AccountRegistered { username: "u1" }
    }

    scenario "Register account with a username that was previously used and then changed" {
      given AccountRegistered { username: "u1" }
      and UsernameChanged { oldUsername: "u1", newUsername: "u1changed", changedAt: "2026-01-01T12:00:00Z" }
      when RegisterAccount { username: "u1", now: "2026-01-10T12:00:00Z" }
      then AccountRegistered { username: "u1" }
    }

    scenario "Register username of closed account before retention period" {
      given AccountRegistered { username: "u1" }
      and AccountClosed { username: "u1", closedAt: "2026-01-07T12:01:00Z" }
      when RegisterAccount { username: "u1", now: "2026-01-10T12:00:00Z" }
      then rejected "Username is already taken"
    }

    scenario "Register changed username before retention period" {
      given AccountRegistered { username: "u1" }
      and UsernameChanged { oldUsername: "u1", newUsername: "u1changed", changedAt: "2026-01-07T12:01:00Z" }
      when RegisterAccount { username: "u1", now: "2026-01-10T12:00:00Z" }
      then rejected "Username is already taken"
    }

    scenario "Register username of closed account after retention period" {
      given AccountRegistered { username: "u1" }
      and AccountClosed { username: "u1", closedAt: "2026-01-07T12:00:00Z" }
      when RegisterAccount { username: "u1", now: "2026-01-10T12:00:00Z" }
      then AccountRegistered { username: "u1" }
    }

    scenario "Register changed username after retention period" {
      given AccountRegistered { username: "u1" }
      and UsernameChanged { oldUsername: "u1", newUsername: "u1changed", changedAt: "2026-01-07T12:00:00Z" }
      when RegisterAccount { username: "u1", now: "2026-01-10T12:00:00Z" }
      then AccountRegistered { username: "u1" }
    }
  }
}

command CloseAccount(username: Username, now: datetime) {
  require UsernameTaken(username) is true
    else reject "Username is not in use"

  emit AccountClosed { username, closedAt: now }

  scenarios {
    scenario "Close account" {
      given AccountRegistered { username: "u1" }
      when CloseAccount { username: "u1", now: "2026-01-10T12:00:00Z" }
      then AccountClosed { username: "u1", closedAt: "2026-01-10T12:00:00Z" }
    }
  }
}

command ChangeUsername(username: Username, newUsername: Username, now: datetime) {
  require UsernameTaken(username) is true
    else reject "Username is not in use"
  require UsernameTaken(newUsername) is false
    else reject "Username is already taken"
  require UsernameRetainedUntil(newUsername) is empty or UsernameRetainedUntil(newUsername) <= now
    else reject "Username is already taken"

  emit UsernameChanged { oldUsername: username, newUsername, changedAt: now }

  scenarios {
    scenario "Change username" {
      given AccountRegistered { username: "u1" }
      when ChangeUsername { username: "u1", newUsername: "u1changed", now: "2026-01-10T12:00:00Z" }
      then UsernameChanged { oldUsername: "u1", newUsername: "u1changed", changedAt: "2026-01-10T12:00:00Z" }
    }

    scenario "Change username to one of a closed account before retention period" {
      given AccountRegistered { username: "u1" }
      and AccountRegistered { username: "u2" }
      and AccountClosed { username: "u2", closedAt: "2026-01-08T12:00:00Z" }
      when ChangeUsername { username: "u1", newUsername: "u2", now: "2026-01-10T12:00:00Z" }
      then rejected "Username is already taken"
    }
  }
}
```

## Conclusion

This example demonstrates how to solve one of the Event Sourcing evergreens: Enforcing unique usernames. But it can be applied to any scenario that requires global uniqueness of some sort.
