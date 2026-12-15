+++
title = "Replacing flume made our actor mailboxes faster"
date = 2026-12-14
path = "2026-12-14-replacing-flume"
description = "Every message sent to a tellus actor passes through its mailbox, and every mailbox was a flume channel, built for many receivers. How a small channel for exactly one receiver made our messaging benchmarks faster, and which two surprises came with it."

[taxonomies]
tags = ["rust","actors","tellus"]

[extra]
image = "brand/social-preview.png"
+++

In [tellus](https://tellus.rs) every message sent to an actor passes through its mailbox, and until recently each mailbox was a [flume](https://crates.io/crates/flume) channel. An actor handles one message at a time, and many senders can put messages into its mailbox, but only the actor takes them out. Flume is a fine crate, but it is built for many receivers, while a mailbox has exactly one.

In the [last post](https://heikoseeberger.de/2026-12-08-opt-in-at-the-type-level/) I promised to tell what happened when we replaced it with a channel of our own.

Spoiler: median times in our messaging benchmarks fell by 6 to 58%, depending on the benchmark and the CPU. But the numbers are not the whole story: the new channel also came with two surprises.

## A hint from the timer hunt

The idea did not come out of nowhere. While we were looking for the cost of timers, we took sampling profiles of our messaging benchmarks, and they kept pointing at a lock: the mutex inside flume's channel, taken on each send and on each receive.

Taking a lock per message is not wrong as such. But a channel for many receivers has to coordinate them, and on the receiving side it takes one item at a time. A mailbox needs no such coordination, because only the actor receives. And under load there are often several messages waiting when the actor wakes up, which it could take all at once under one lock.

Hence I opened [issue #528](https://github.com/tellus-rs/tellus/issues/528) to find out whether a channel built for one receiver would do better, and started to write one.

## One lock, one batch

In the end our channel is pretty small. Senders and the receiver share a `Shared`, which holds a mutex around the `State`, the queue plus the receiver's waker, and a few atomics, e.g. whether the channel is closed and how many items are left in the receiver's batch:

```rust
struct Shared<T> {
    state: Mutex<State<T>>,
    closed: AtomicBool,
    sender_count: AtomicUsize,
    batch_len: CachePadded<AtomicUsize>,
}

struct State<T> {
    queue: VecDeque<T>,
    waker: Option<Waker>,
}
```

To send an item, a sender locks `state`, pushes the item to the back of the queue and takes the waker out:

```rust
pub(crate) fn send(&self, item: T) -> Result<(), T> {
    let mut state = self.shared.lock();
    // Under the lock, else an item can slip in after `close_and_drain`!
    if self.shared.closed.load(Ordering::Relaxed) {
        return Err(item);
    }
    state.queue.push_back(item);
    let waker = state.waker.take();
    drop(state);

    if let Some(waker) = waker {
        waker.wake();
    }
    Ok(())
}
```

The receiver puts its waker there when it finds nothing to receive and has to wait. Taking it out means that only the first sender after that wakes the receiver, while the following ones find no waker and skip the wake-up.

More interesting is the receiver, which keeps a second `VecDeque`, the batch:

```rust
fn poll_recv(&mut self, cx: &mut Context<'_>) -> Poll<Option<T>> {
    if !self.batch.is_empty() {
        return Poll::Ready(self.pop());
    }

    let mut state = self.shared.lock();
    refill(&mut self.batch, &self.shared.batch_len, &mut state);
    if !self.batch.is_empty() {
        drop(state);
        return Poll::Ready(self.pop());
    }

    // No sender left: Ready(None), else store the waker and return Pending
}
```

As long as the batch holds items, the receiver takes the next one without touching the lock at all. Once the batch is empty, `refill` swaps it with the shared queue, which is one `mem::swap` of two `VecDeque`s under the lock. If the queue was empty too, the receiver returns `None` once no sender is left, and otherwise stores its waker and waits for the first sender to take it out.

If ten messages arrived in the meantime, the actor gets all ten for the price of one lock. In return the senders get an empty queue with the buffer the batch had used before. Once both buffers are big enough for the batches they see, they are reused without allocating.

## The numbers

First we asked [hotpath](https://hotpath.rs), which counts the instructions of a function under Valgrind. In our profiling workload with flume, `mailbox::recv` took 278 instructions per message and allocated now and then, 7 bytes per message on average. With the new channel it took 111 and allocated nothing.

Of course, fewer instructions do not have to mean faster messaging, so we also ran the [stack sweep](https://heikoseeberger.de/2026-12-01-stack-position/) from two posts ago, which measures each benchmark at 16 stack shifts, on x86_64 and on Neoverse-N2.

On Neoverse-N2, `fan_out`, where one actor sends to four workers, took 58% less time, and `flood`, where a single actor processes 100,000 messages from one sender, 46 to 53% less. On x86_64 the same benchmarks took 24% and 30 to 33% less time. Even `queued`, with several concurrent senders, took 12 to 13% less time on Neoverse-N2 and 6 to 9% less on x86_64.

What I liked best was not the size of these numbers but their shape, because in the stack post a single benchmark could swing by tens of percent depending on where the stack lay. Here `flood/unbounded` on Neoverse-N2 took 52 to 54% less time at each of the 16 shifts.

## Surprise one: a message nobody receives

Writing the channel ourselves forced us to decide what closing it means, and that led us to a bug in our termination sequence. When an actor terminates, tellus drains its mailbox and drops the messages still queued. But other actors may still hold a reference to the terminated actor, and with flume its mailbox stayed open for a moment after the drain.

So a message sent right after the drain was accepted. It landed in a mailbox nobody would ever read again, was not logged as a dead letter, and stayed in memory until the last reference to the actor was gone. Worse, if the sender used `ask` to wait for a reply, it could sit there until the timeout instead of learning that the actor had terminated.

Our channel closes and drains in one step under its lock, with `close_and_drain`. From then on, the `closed` check in `send`, which you saw above, refuses each message: `tell` logs it as a dead letter, and a local `ask` fails right away with `AskError::ActorTerminated`.

## Surprise two: the memory a burst leaves behind

Swapping buffers has a downside. We noticed it while the change was under review, but a fix needed its own measurements, so we merged the channel and followed up with [an issue](https://github.com/tellus-rs/tellus/issues/530).

Of course a `VecDeque` keeps its capacity when it is emptied, but we had not thought through what that means for a mailbox. We sent an actor a million `u64` messages. It processed every one, went idle, and still held 25 MB of empty buffer space, for as long as it lived. Flume had the same problem, but with our two buffers it could get twice as bad.

With [#574](https://github.com/tellus-rs/tellus/pull/574) we free a buffer whose capacity exceeds 1,024 items once the receiver parks. Buffers of up to 1,024 items are kept and reused, larger ones are freed, and the next large burst pays for growing them again. So an idle actor now keeps at most two buffers of 1,024 items, where flume kept room for its largest backlog for as long as the actor lived.

On paper this cap is a few instructions in `poll_recv`, which should not matter. In practice the stack sweep said that `flood/unbounded` and `ping_pong/pairs/1` got slower on Neoverse-N2 in each of 8 jobs, by 3.3% in the median.

[cosmir17](https://github.com/cosmir17) found out why, and it fits the story of the stack post nicely. Rust splits a crate into several codegen units, which LLVM optimizes separately, and the cap changed whether `poll_recv` ended up in the same unit as `VecDeque::pop_front`. That changed the machine code of the path each message takes through `poll_recv`. Built with a single codegen unit, the cap cost both benchmarks next to nothing.

We accepted the 3.3% and kept the cap, since 25 MB kept after a single burst is a real problem and a codegen unit boundary is not.

## Flume is gone

Once the mailbox ran on our channel, flume remained in two places: the queues of the cluster's connections and a handful of queues for joining and probing other nodes. With [#536](https://github.com/tellus-rs/tellus/pull/536) we moved them over as well, and the [cluster benchmarks](https://github.com/tellus-rs/tellus/actions/runs/45282836904) took up to 4% less time. Since [#538](https://github.com/tellus-rs/tellus/pull/538), tellus no longer depends on flume.

Would I recommend writing your own channel? Usually not. But a mailbox is a special case, with one receiver which takes everything that has arrived, and for that case a little over 200 lines of code beat a general-purpose crate by a wide margin. If you want to take a look, the channel is in [channel.rs](https://github.com/tellus-rs/tellus/blob/main/tellus/src/channel.rs), tests included.

*My thoughts, my writing, **reviewed** by AI because English is not my native language and to keep me from talking nonsense.*
