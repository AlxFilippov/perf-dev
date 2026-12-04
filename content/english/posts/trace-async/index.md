+++
title = 'Trace.beginAsyncSection in Perfetto SQL: Why the Slices Are Missing from thread_track'
summary = "The difference between thread_track and process_track in Perfetto SQL: why Trace.beginAsyncSection markers don't show up in Macrobenchmark queries and how to fix it."
date = 2026-02-15T07:07:07+01:00
draft = false
tags = ["perfetto", "sql", "android", "macrobenchmark", "trace", "async", "performance", "thread-track", "process-track"]
categories = ["Android Performance"]
series = ["Android Performance Analysis"]
+++

## Documentation
> * [Trace.beginSection/endSection](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:tracing/tracing/src/androidMain/kotlin/androidx/tracing/Trace.android.kt;l=123)
> * [Trace.beginAsyncSection/endAsyncSection](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:tracing/tracing/src/androidMain/kotlin/androidx/tracing/Trace.android.kt;l=169)

## Background

I needed to collect custom metrics placed across the codebase with `Trace.beginAsyncSection`, run them through `tests and Macrobenchmark`, and put everything into a single report after the test run.

In [Macrobenchmark](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview) I tried to pull the custom metrics out with [TraceMetric](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:benchmark/benchmark-macro/src/main/java/androidx/benchmark/macro/Metric.kt;l=486?q=TraceMetric&sq=), following the [ActivityResumeMetric](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:benchmark/benchmark-macro/src/main/java/androidx/benchmark/macro/Metric.kt;l=449?q=TraceMetric) example.

#### The example from the docs I started from
```SQL
 SELECT 
      slice.name as name,
      slice.ts as ts,
      slice.dur as dur
     FROM slice
        INNER JOIN thread_track on slice.track_id = thread_track.id
        INNER JOIN thread USING(utid)
        INNER JOIN process USING(upid)
        WHERE
            process.name LIKE ${captureInfo.targetPackageName}
                AND slice.name LIKE "activityResume"
```
##### Result

**Nothing.** Not a single row in the table.
Yet I could see the slices in the `TraceViewer`. The metrics were in a superposition.

#### The investigation
I went back to the documentation, and it says that `asynchronous events do not need to be nested`.
Behind that phrase hides a fact that matters much more for SQL analysis: asynchronous events are not bound to a specific thread (TID). They are bound to the process (PID).
So in the Perfetto database they live not in `thread_track` but in `process_track`.
When we write `INNER JOIN thread_track`, we literally tell the database: give me only what has a `Thread ID`. An async slice doesn't have one — it lives at the process level.

* `AI` hallucinations
> `AI` tells me (I checked again while writing this) that this is stated in the documentation, but it isn't. Such is life.

##### Fixing the missing metrics recorded with Trace.beginAsyncSection/endAsyncSection

* This is how you query metrics recorded with `Trace.beginSection/endSection`, because they are recorded within a single thread:
```SQL
  FROM slice
        INNER JOIN thread_track on slice.track_id = thread_track.id
        INNER JOIN thread USING(utid)
        INNER JOIN process USING(upid)
```

* And this is how you query `beginAsyncSection/endAsyncSection`:
```SQL
FROM slice
INNER JOIN process_track ON slice.track_id = process_track.id
INNER JOIN process USING(upid)
```

#### What's the difference?
* **Async slices live in process_track, synchronous ones live in thread_track.**

### Takeaway

Check up front how the metrics are recorded in the code, and adjust your `SQL` queries against the `Perfetto` tables accordingly.
