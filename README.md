# TFLite Profiler User Guide

**TFLite Profiler** runs a `.tflite` model repeatedly on your phone to measure inference time, throughput, CPU usage, and changes in memory use. Use it to check whether a model can keep up with a target frame rate or to compare CPU and GPU performance on the same device.

**[Download the Android APK · v0.1.1](https://github.com/deepixel-inc/TFLite-Profiler-App-Public/releases/tag/v0.1.1)** · Requires Android 8.0 or later

For most modern Android phones, install the **[arm64-v8a APK](https://github.com/deepixel-inc/TFLite-Profiler-App-Public/releases/download/v0.1.1/Deepixel-TFLite-Profiler-arm64-v8a.apk)**. Choose `armeabi-v7a` for 32-bit ARM devices or `x86_64` for 64-bit x86 devices and emulators.

**Upgrading from v0.1.0?** Android installs v0.1.1 as a separate app because the package name changed. Your previous settings won’t carry over.

The screenshots below show the built-in sample model running on a Galaxy S22.

## 1. Run your first benchmark

<table>
<tr><th width="43%">Main screen</th><th>Getting started</th></tr>
<tr>
<td valign="top"><img src="images/start.png" alt="Main screen with model selection, CPU Only, XNNPACK, GPU, two benchmark modes, and four numeric settings" width="100%"></td>
<td valign="top">

**① Select a model**<br>
Tap **Use sample model** to try the built-in example. To test your own model, tap **Select Model (.tflite)** and choose a file on your device. The **Run Benchmark** button becomes available once you select a model.

**② Check the settings**<br>
For your first run, select **XNNPACK** and **Real-time FPS** and use the default values below.

- **Threads** (1) · Number of inference threads requested.
- **Target FPS** (30) · Target number of frames per second.
- **Warm-up Runs** (10) · Runs excluded from the statistics.
- **Benchmark Runs** (50) · Runs included in the statistics.

**③ Run the benchmark**<br>
Tap **Run Benchmark**. When the run finishes, scroll down to see the results. For the sample model, <code>192/192 outputs verified</code> means all 192 values from the final inference matched the expected output.

</td>
</tr>
</table>

> **Save your results** by tapping the copy icon next to **DETAILED RESULTS** and pasting the report into your notes. Settings save automatically. Starting another run, selecting a different model, or changing a setting clears the previous results.

## 2. Choose a benchmark mode and accelerator

| What do you want to measure? | Mode | Key metrics |
|---|---|---|
| Can inference keep up with a 30 FPS camera feed? | **Real-time FPS** with Target FPS set to 30 | Actual FPS, Over budget, P95 |
| How many inferences can the model run per second? | **Max Performance** | Inferences/s, Inference Time |
| Which accelerator is fastest for this model? | **Max Performance** with only the accelerator changed between runs | Inference Time, P95 |

**Real-time FPS** fills the time left after each inference with extra calculations on the same thread. This helps reduce variation in CPU load. The device still controls clock speed and how work is distributed across cores.

**Max Performance** disables Target FPS and runs inferences back to back without extra calculations.

| Accelerator | How it works |
|---|---|
| **CPU Only** | Uses the built-in CPU operations. The benchmark stops if the app detects delegated operations or cannot verify the execution plan. |
| **XNNPACK** | Uses a library of operations optimized for CPUs. |
| **GPU** | Uses the GPU on Android or Metal on iOS. Depending on the model, some operations may still run on the CPU. |

## 3. Read the benchmark summary

<table>
<tr><th width="43%">Benchmark Summary</th><th>How to read the sample results</th></tr>
<tr>
<td valign="top"><img src="images/card.png" alt="Benchmark summary for add.tflite showing 0.0018 ms average inference time, 30.00 FPS, and the copy button for detailed results" width="100%"></td>
<td valign="top">

**Model / Model Size** · The selected file name and size. The sample model <code>add.tflite</code> is just 544 bytes.

**Inference Time** · Average elapsed time per inference, excluding the extra calculations used to maintain CPU load.

**Actual FPS** · Measured frame count divided by elapsed time in seconds. The sample reached its target of **30.00 FPS**. To measure peak throughput, switch to Max Performance and check **Inferences/s**.

**Est. Inference CPU** · Estimated CPU usage for inference, based on the share of frame time the calling thread spent executing inference on the CPU.

**App Memory Δ** · Change in memory use across the entire app from just before model creation to the end of the benchmark. In this example, memory use increased by **3.47 MiB**.

**CPU ID (most frames) / Avg. CPU Freq** · The core observed most often immediately after inference and the average of all collected frequency samples.

</td>
</tr>
</table>

## 4. Identify bottlenecks in detailed results

<table>
<tr><th width="43%">Detailed Results</th><th>What to look for</th></tr>
<tr>
<td valign="top"><img src="images/details.png" alt="Detailed 30 FPS results showing frame time, dummy workload, zero over-budget runs, latency percentiles, and hardware readings" width="100%"></td>
<td valign="top">

**Did any inference exceed the frame budget?**

At 30 FPS, each frame has about **33.33 ms**. **Frame** shows the average total frame time. **Dummy** shows how much time the extra calculations took. **Over budget 0/50** means all 50 inferences finished within the budget. The app does not count dropped frames from an actual camera feed.

**How often does inference slow down?**

- **Min / Max** · Shortest and longest inference times.
- **P50** · Median inference time.
- **P90 / P95 / P99** · Percentiles that highlight slower runs. A P95 of 40 ms means about 95% of inferences finished within 40 ms.
- **Std. dev.** · Standard deviation of inference times.

**Why do the CPU readings differ?**

**Thread CPU** measures the CPU time used by the thread calling inference. **Process CPU** includes the dummy workload and other app threads, normalized by the number of logical cores. In this example, inference was brief enough that **Est. Inference CPU** was below 0.01% even though **Process CPU** reached 16.68%.

**How long did setup take?**

**Model creation** measures the time to create the model object from data already in memory. **Initialization** covers accelerator setup through tensor allocation. **Measured time** covers the benchmark runs and excludes warm-up.

</td>
</tr>
</table>

## 5. Compare results consistently

1. Use the same device and model when comparing settings. Keep power-saving and charging conditions consistent. Minimize background activity and let the device cool before starting.
2. Change **one setting at a time**. Repeat each configuration several times and record both average inference time and P95.
3. Check **Battery**, **Battery temp**, and **Thermal** before and after each run. If the thermal state changes, let the device cool and repeat the benchmark.
4. If two models both reach 30 FPS, compare **Inference Time** and **P95**. A model with a P95 of 12 ms leaves more time for preprocessing and postprocessing than one with a P95 of 28 ms.

## Frequently asked questions

### Is it normal to see Output 0 · 4096 bytes?

Yes. The first output tensor contains 4,096 bytes. The profiler uses zero-filled input for your own models, so this result alone cannot tell you how accurate the predictions are.

### Why do some metrics show N/A?

The app omits CPU usage percentages when the measured run lasts less than 10 ms. Increase **Benchmark Runs** to collect a longer sample. On Android, Max Performance skips CPU frequency readings for the first 100 ms. Some devices also restrict access to sensor data. On iOS, CPU core IDs, CPU frequency, and battery temperature are unavailable.

### What should I do if the model fails to run?

Try the built-in sample first, then run your own model with **CPU Only**. Version 0.1.1 supports a single input tensor of type `FLOAT32`, `INT32`, `UINT8`, or `INT64`. It does not support `INT8` inputs or multiple input tensors. If only GPU mode fails, use CPU Only or XNNPACK.
