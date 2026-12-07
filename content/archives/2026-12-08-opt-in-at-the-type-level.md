+++
title = "Opt-in at the type level"
date = 2026-12-08
path = "2026-12-08-opt-in-at-the-type-level"
description = "Timers made every tellus actor slower, including the ones which never start a timer. How an associated type on the Actor trait lets those actors run a loop without any timer code, and what that costs."

[taxonomies]
tags = ["rust","actors","tellus"]

[extra]
image = "brand/social-preview.png"
+++

In my [last post](https://heikoseeberger.de/2026-12-01-stack-position/) I promised to show how timers ended up in [tellus](https://tellus.rs) without slowing down the actors which do not use them. A timer lets an actor send itself a message after a delay, e.g. to forget a temperature reading once it has gone stale. As it turned out, timers were the first feature which all actors had to carry along, whether they used them or not, and that made some of our benchmarks slower.

In this post we take a look at that cost, at how an associated type on the `Actor` trait removed it, and at what this solution costs in turn.

## Timers for every actor

The first version of timers, contributed by [cosmir17](https://github.com/cosmir17), gave each actor context a `start_timer` method and each run loop the code to wait for a timer. Even an actor without timers had to check for one on each message, and that check failed our performance gate, the [stack sweep](https://heikoseeberger.de/2026-12-01-stack-position/) from my last post, on both architectures.

Of course, giving up was not an option! We built four different designs of the run loop, all trying to make the check for a due timer cheaper, and swept all of them. But each one failed on x86_64, with its slowest failing benchmark between 3.8% and 17.4% behind the version without timers.

If you are curious, the [timer cost investigation](https://github.com/tellus-rs/tellus/blob/main/docs/investigations/timer-cost/README.md) has the details, including the rejected variants as patches.

Most actors never need a timer. In the [getting started tutorial](https://tellus.rs/docs/tutorials/getting-started/), the device uses one to forget stale readings, but the device manager, the groups and the queries get along without one. Making the check cheaper for all of them was the wrong goal. Instead, we wanted actors without timers to run no timer code at all.

## An associated type for the timer mode

Let's look at that device actor, from [step 8](https://tellus.rs/docs/tutorials/getting-started/stale-readings/) of the tutorial, which forgets its reading once `STALE_AFTER` has passed without a new one. It opts in to timers by declaring `type Timers = Timed`:

```rust
impl Actor for Device {
    type Message = DeviceMessage;
    type State = Option<f64>;
    type Error = InvalidReading;
    type Timers = Timed;
    type Stash = Unstashed;

    // init and receive
}
```

In `receive`, each new reading restarts the timer, and the `Expire` message clears the reading. Notice that the context type names `Self::Timers`, which an actor without timers can leave out, since the context is untimed by default:

```rust
fn receive(
    &self,
    context: &ActorContext<Self::Message, Self::Timers>,
    incoming: Incoming<Self::Message>,
    last_reading: Self::State,
) -> Result<Control<Self::State>, Self::Error> {
    // ...
    match message {
        // ...

        DeviceMessage::Record(degrees) => {
            context.start_timer("stale", DeviceMessage::Expire, STALE_AFTER);
            Ok(Control::Continue(Some(degrees)))
        }

        DeviceMessage::Expire => Ok(Control::Continue(None)),

        // ...
    }
}
```

All other actors of that tutorial declare `type Timers = Untimed`. `Timers` is an associated type of the `Actor` trait, bounded by `TimerMode`, which has two implementations: `Untimed` and `Timed`, plain unit structs. In `init` and `receive` the actor gets a context which carries the mode as a type parameter, and `start_timer` and `cancel_timer` are defined in an `impl` block for timed contexts only:

```rust
impl<M, S> ActorContext<M, Timed, S>
where
    S: StashMode,
{
    pub fn start_timer(&self, key: &'static str, message: M, delay: Duration) {
        // ...
    }

    pub fn cancel_timer(&self, key: &'static str) {
        // ...
    }
}
```

As a consequence, if we call `start_timer` in an untimed actor like the device manager, our code does not compile: the method does not exist on its context, and rustc reports error E0599.

## Choosing the loop before spawning

How does that declaration get the device a different run loop? Catching a misplaced `start_timer` at compile time is nice, but it does not make anything faster. For that, we let the mode also pick the run loop, through a sealed trait which `TimerMode` extends. That trait is hidden in a private module, and its methods need a token which only tellus can create, so nobody outside tellus can add a third mode or call these methods.

Each mode names the timer table its context holds and the function which spawns its actors:

```rust
impl Sealed for Untimed {
    type Table<M> = ();
    // spawn calls actor_context::spawn_untimed
}

impl Sealed for Timed {
    type Table<M> = RefCell<TimerTable<M>>;
    // spawn calls actor_context::spawn_timed
}
```

`Table` is a generic associated type, since the table holds messages of the actor's type `M`. For an untimed actor it is `()`, which means its context holds no table at all. In our benchmark at that time, an untimed context took 144 bytes and a timed one 304 bytes.

When we spawn an actor, tellus calls `spawn` on its `Timers` type, which the compiler resolves to one of two functions. Each one starts a task running its own loop, expanded from one macro: the untimed loop waits for the stop signal and the mailbox, the timed loop also for the next due timer. Neither loop checks a mode at runtime, because we made the decision through the type before spawning the task.

Did that help? Yes! We compared the generated code of the untimed loop with the loop from before timers, function by function, on both architectures, and the path a message takes was identical. The stack sweep agreed, with no benchmark failing, and timers shipped like that in tellus 0.5.

## Stashing, the same way

Shortly after, cosmir17 also contributed stashing, which shipped in tellus 0.6. An actor stashes a message it cannot handle yet and gets it back later with `unstash_all`.

Like timers it needs a check in the run loop, and like timers that check failed our sweep: `persist/no_snapshots` got 5.1% slower on Neoverse-N2, for actors which never stash anything.

This time we tried just one cheaper variant, which failed as well, before going for the opt-in: a second associated type `Stash` with the modes `Unstashed` and `Stashed`, which keeps actors without a stash on the loop they had before.

Since the two modes are independent, tellus now has four loops for an actor, one for each combination, and four more for an event-sourced actor. When spawning, it picks one of them in two static steps.

## What it costs

Well, it is not free. Rust has no stable defaults for associated types, which is why we have to spell out `type Timers` and `type Stash` in each `impl Actor`, even if the actor wants neither.

Back then, that meant adding a line to 178 implementations in our workspace, and for users it means two more lines in each actor, which they do not need to think about until they want a timer or a stash. Also, the mode is fixed per actor type. An actor which needs a timer only now and then runs the timed loop all the time, and pays for it even while no timer is pending.

In exchange, an actor pays for a feature only when it declares it, and the compiler enforces that in both directions: an untimed actor cannot start a timer, and a timed actor cannot accidentally run the loop without timers. Ain't that a pretty good deal for two lines per actor?

In the next post we will look at the mailbox itself. We replaced the channel underneath it with a channel of our own, and the messaging benchmarks got 6 to 58% faster.

Until then, take a look at [timers.rs](https://github.com/tellus-rs/tellus/blob/main/tellus/src/timers.rs) for the modes and at [step 8 of the getting started tutorial](https://tellus.rs/docs/tutorials/getting-started/stale-readings/) for a timed actor in action.

*My thoughts, my writing, **reviewed** by AI because English is not my native language and to keep me from talking nonsense.*
