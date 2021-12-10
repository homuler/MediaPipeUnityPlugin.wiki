:construction:

# API Overview
It is assumed that you have read the [Framework Concepts](https://google.github.io/mediapipe/framework_concepts/framework_concepts.html) article, so if you haven't read it yet, I recommend you do.

> :warning: MediaPipe does not publish API documentation (AFAIK), so it is possible that the usage described in this wiki is incorrect.

## `CalculatorGraph`
> [mediapipe/framework/calculator_graph.h](https://github.com/google/mediapipe/blob/cf101e62a9d49a51be76836b2b8e5ba5c06b5da0/mediapipe/framework/calculator_graph.h)
> ```cpp
> // The class representing a DAG of calculator nodes.
> //
> // CalculatorGraph is the primary API for the MediaPipe Framework.
> // In general, CalculatorGraph should be used if the only thing you need
> // to do is run the graph (without pushing data in or extracting it as
> // the graph runs).
> ```

### Initialization
To run `CalculatorGraph`, you need to initialize it.

The simplest way is to initialize an instance with a text representing `CalculatorGraphConfig`.
```cs
var configText = "your favorite config";
var calculatorGraph = new CalculatorGraph(configText);
```

The problem with this method is that it does not raise an error if the config format is invalid.\
To validate the format, initialize `CalculatorGraphConfig` first and then initialize `CalculatorGraph` with it.

```cs
var configText = "your favorite config";
var config = CalculatorGraphConfig.Parser.ParseFromTextFormat(configText);
var calculatorGraph = new CalculatorGraph(config);
```

> :bulb: With the latter method, you can manipulate `CalculatorGraphConfig` freely, so you can modify the config dynamically.

#### GPU Compute
To enable GPU compute, you need to set `GpuResources`.
See [GpuResources](#gpuresources) for more information on how to initialize `GpuResources`.

```cs
var gpuResources = GpuResources.Create().Value();
calculatorGraph.SetGpuResources(gpuResources);
```

### Setup Output Streams
Once the initialization is done, you can run `CalculatorGraph`, but you still need to do some work before running to receive the output.

#### Polling
In order to poll the output, you need to initialize `OutputStreamPoller`.

```cs
// Suppose the name of the output stream is `face_landmarks` and the output type is `NormalizedLandmarkList`.
var poller = calculatorGraph.AddOutputStreamPoller<NormalizedLandmarkList>("face_landmarks").Value();
```

`OutputStreamPoller` initialized like above won't return if the output stream does not have next output.\
For example, if you try to get the output from `face_landmarks` stream but there are no faces in the input image, the main thread will hang.\
To avoid this, pass `observeTimestampBounds` option:

```cs
var poller = calculatorGraph.AddOutputStreamPoller<NormalizedLandmarkList>("face_landmarks", true).Value();
``` 

#### Callbacks
You can also receive the output asynchronously using callbacks.

### Start Running

## `Status`/`StatusOr`
## `GpuResources`

# Importing to existing projects

# Loading dependent assets

# Coordinate Transformation

# Annotate images

# Logging