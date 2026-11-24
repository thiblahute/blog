---
title: "GStreamer 2.0: towards transactional dynamic pipelines"
date: 2026-12-08T09:00:00-03:00
slug: gstreamer-2-0-towards-transactional-dynamic-pipelines
tags: [planet, gstreamer, rust, gstreamer-2, igalia]
draft: true
---

In my [previous post]({{< relref "/posts/gstreamer-2-0-at-the-gstreamer-conference-2026" >}}),
I summarized the GStreamer 2.0 session at the GStreamer Conference and my talk
there. This one is about what I have been working on since then, towards what I
call **transactional dynamic pipelines**: the control task, which is their
foundation, and a first transaction API, which has just landed.

## Where this comes from

As I explained in the previous post, I think some of the long standing issues of
GStreamer need a deep rework of the core, and the one I want to solve first is
editing a running pipeline, which is too complex and too easy to get wrong in
1.x.

As a reminder, the prototype is a [new GStreamer core written in Rust][repository],
with no GLib in it, and it is guided by two principles: moving complexity out
of elements and applications into the core, and using Rust's types to enforce
rules that would otherwise only live in the documentation.

The design separates the **data plane**, where pad tasks move the data, from the
**control plane**, where one task per pipeline handles its state changes and
every edit of its graph. Both
run on an executor which drives their futures. The core provides an `Executor`
trait and a default worker pool, and an application can implement the trait to
integrate with its own threads or event loop (there are no adapters for tokio,
GLib or game engines yet).

![The design: an executor running pad tasks on the data plane and one control task on the control plane](scheduling-design.svg)

## The goal: transactional dynamic pipelines

The goal is to stage edits to a running pipeline (adding, removing, relinking or
swapping a branch) and then commit them together, or roll them back. Most dynamic pipelines are really "at this point, switch to that", so I
also want to be able to prepare the replacement ahead of time and schedule the
switch on a stream position, the end of the stream or a clock time. A first
version of the transaction part has landed and I describe it below, but
scheduling the switch is not implemented yet, the demo below shows where I am
heading.

For an edit triggered on a pad, the idea is to hold the matching buffer or
event while the control task applies the edit, and then let it continue through
the new graph. It is the 1.x blocking pad probe, with the relinking taken out of
the streaming thread.

{{< demo src="demos/scheduled-switch.html" title="A scheduled switch, step by step" height="700px" >}}

Grouping edits into a transaction needs one place that orders them, and this is
what the control task provides. When I gave the talk, state changes were already
running there. Since then, graph operations, messages and the choice of stream
mode moved there too ([MR !8][mr8] and [MR !9][mr9]), and the first transaction
API landed on top of it ([MR !10][mr10]).

## One place for state changes and graph edits

1.x already protects state changes and other operations with locks. What is
new here is that the pipeline has one owner, its control task, which orders
state changes and edits together.

`set_state`, adding and removing elements, and linking and unlinking pads are
now requests to that task, which handles them one at a time. If an element is
added while the pipeline is changing state, the add waits for that state change
to finish, then brings the element to the new state, so nothing edits the graph
while a state change walks it. Going up, an element can refuse a
state change, and the elements that already made it are taken back down. Going
down, it cannot refuse, so cleanup always happens.

Each request is still applied on its own: removing a playing branch and adding
its replacement are two separate edits. Grouping them is what the transaction
API, below, adds. The design notes on [states][states] and [tasks][tasks] give
the details.

## Messages see the same graph

Elements post their messages, such as errors, warnings and end of stream,
through the pipeline. The control task reads them before passing them on to the
application's bus, so it sees each message against the current graph.

End of stream is the main use: the pipeline posts its own EOS once every sink
has finished, counting the sinks added or removed while it runs. An application
waits for the whole pipeline, not just its fastest branch. The
[bus API example][bus-example] shows how to read messages until EOS or an error,
and the [design note on messages][messages] gives the details.

## The pipeline decides the stream mode: push or pull

Each link either pushes, driven from upstream, or pulls, driven from downstream.
Until now, callers had to pick the mode themselves. Now elements declare what
their pads can do and what they prefer, and the pipeline picks the mode of each
link when it goes to `Paused`, falling back to pushing when pulling can not work
(and failing with an error naming the pad when nothing works). Switching the mode of
a link that is already running is not implemented yet (see the
[design note on activation][activation] for the details).

## A first transaction API

On top of that, [MR !10][mr10] adds a first transaction API. A transaction
records a set of edits to a running pipeline and makes them all at once. For
instance, this replaces the `old` element with `new` while the pipeline keeps
playing:

```rust
let new = Element::builder::<Identity>().build()?;
let mut transaction = pipeline.transaction();
transaction.add(pipeline.bin(), &new).await?;
transaction.unlink(&source.src_pads()[0], &old.sink_pads()[0]);
transaction.unlink(&old.src_pads()[0], &sink.sink_pads()[0]);
transaction.link(&source.src_pads()[0], &new.sink_pads()[0]);
transaction.link(&new.src_pads()[0], &sink.sink_pads()[0]);
transaction.remove(&old);
transaction.commit().await?;
```

When an element is added in a transaction, it is *staged*, meaning that it
joins its bin and is brought up to the pipeline's state, but no further than
`Paused`, so its tasks exist but do not run. Only the transaction can link it, which means it does
not receive any data before the commit. Everything else (the links to make or
break, the bin boundaries to retarget and the elements to remove) is only
recorded until then.

The commit is a single request to the control task. It checks everything it can
before touching the graph, and if something fails after the first edit, it
undoes what it already did, so in the end either every edit is made or none
is. The staged elements then join the live graph and start, and the removed ones
are taken down to `Null` and out of their bin. A transaction that is dropped,
aborted or refused takes its staged elements back out, and the pipeline posts
`TransactionCommitted` or `TransactionAborted` (with the reason) on its bus.

This first version has its limits. Past `Ready`, a commit only edits links
that push, and the tasks pushing through a link it edits are stopped during the
commit, so the work they were in the middle of is dropped and the element has to
redo it. A commit also applies its edits as soon as the control task gets to
it, not at a given point of the stream. Finally, as a staged element does not
see any data, how staging works with elements like `decodebin`, which only
create their output pads once data has gone through them, is being worked on.

The [transaction API documentation][transaction-doc] and the
[design note on states][states-tx] give more details on how it works.

## What is next?

My next step is to bring in the notion of a clock, and some notion of
prerolling, then to start porting elements from gst-plugins-rs, so the
prototype can do more than move test buffers around. On
the transaction side, scheduling a transaction, so it is committed at a given point
of the stream as in the demo above, and setting properties as part of one come
later.

Until then, the elements are still `fakesrc`, `identity`, `tee` and `fakesink`:
this is a core you can test, not something you can play a video with. To try
it:

```sh
git clone https://gitlab.freedesktop.org/thiblahute/gstreamer2
cd gstreamer2
cargo test --workspace
cargo doc --workspace --no-deps --open
```

If you have dynamic pipeline use cases that are hard to get right with 1.x, I
would like to hear about them, come talk to me on the GStreamer channels!

[repository]: https://gitlab.freedesktop.org/thiblahute/gstreamer2
[mr8]: https://gitlab.freedesktop.org/thiblahute/gstreamer2/-/merge_requests/8
[mr9]: https://gitlab.freedesktop.org/thiblahute/gstreamer2/-/merge_requests/9
[mr10]: https://gitlab.freedesktop.org/thiblahute/gstreamer2/-/merge_requests/10
[transaction-doc]:
  https://thiblahute.pages.freedesktop.org/gstreamer2/gst/transaction/index.html
[states-tx]:
  https://thiblahute.pages.freedesktop.org/gstreamer2/doc/design/states/index.html#transactions
[bus-example]:
  https://thiblahute.pages.freedesktop.org/gstreamer2/gst/bus/index.html
[states]:
  https://thiblahute.pages.freedesktop.org/gstreamer2/doc/design/states/index.html
[tasks]:
  https://thiblahute.pages.freedesktop.org/gstreamer2/doc/design/tasks/index.html
[messages]:
  https://thiblahute.pages.freedesktop.org/gstreamer2/doc/design/messages/index.html
[activation]:
  https://thiblahute.pages.freedesktop.org/gstreamer2/doc/design/activation/index.html
