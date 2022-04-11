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
To enable GPU computing, you need to set `GpuResources`.
See [GpuResources](#gpuresources) for more information on how to initialize `GpuResources`.

```cs
var gpuResources = GpuResources.Create().Value();
calculatorGraph.SetGpuResources(gpuResources);
```

### Setup Output Streams
Once the initialization is done, you can run `CalculatorGraph`, but you still need to do some work before running to receive the output.\
This section shows how to configure `OutputStreamPoller`. For other options, please refer to [Advanced Topics](https://github.com/homuler/MediaPipeUnityPlugin/wiki/Advanced-Topics#getting-output-from-stream).

```cs
// Suppose the name of the output stream is `out` and the output type is `string`.
var poller = calculatorGraph.AddOutputStreamPoller<string>("out", true).Value();
```

### Start Running
Now you can start running your `CalculatorGraph`!

```cs
calculatorGraph.StartRun().AssertOk();
```

If your graph can receive `SidePacket`, you can set it here.

```cs
var sidePacket = new SidePacket();

sidePacket.Emplace("num_faces", new IntPacket(2));
sidePacket.Emplace("with_attention", new BoolPacket(true));

calculatorGraph.StartRun(sidePacket).AssertOk();
```

### Send Input Packets
In order to actually make `CalculatorGraph` do meaningful work, you need to stream `Packet`s into the input stream.

```cs
var timestamp = new Timestamp(0);

// Suppose the name of the input stream is `in` and the input type is `string`.
calculatorGraph.AddPacketToInputStream("in", new StringPacket("Hello World!", timestamp)).AssertOk();
```

See [`Timestamp`] to know how to set up `Timestamp`.

### Receive Output Packets
Now that you have sent inputs to `CalculatorGraph`, you can finally receive the outputs.\
This section shows how to use `OutputStreamPoller` to receive outputs.

```cs
// Suppose the name of the output stream is `out` and the output type is `string`.
var packet = new StringPacket();

if (poller.Next(packet))
{
    Debug.Log(packet.Get());
}
```

The above code is so simple, but in fact, there are many things to keep in mind here.\
Please refer to [Advanced Topics](https://github.com/homuler/MediaPipeUnityPlugin/wiki/Advanced-Topics#getting-output-from-stream) for more details.

### Dispose `CalculatorGraph`
If your work is done, dispose of `CalculatorGraph` to free up resources.

First, close the input source.

```cs
// Suppose the name of the input stream is `in`.
calculatorGraph.CloseInputStream("in").AssertOk();
```

If there are several input sources, you may want to close them at once.

```cs
calculatorGraph.CloseAllPacketSources().AssertOk();
```

After that, stop `CalculatorGraph`.

```cs
calculatorGraph.WaitUntilDone().AssertOk();
calculatorGraph.Dispose();
```

## `GpuResources`

## `Status`/`StatusOr`

## `Timestamp`

# Importing to existing projects

# Loading dependent assets

# Coordinate Transformation

# Annotate images

# Logging