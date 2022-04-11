:construction:

# API Overview
It is assumed that you have read the [Framework Concepts](https://google.github.io/mediapipe/framework_concepts/framework_concepts.html) article, so if you haven't read it yet, I recommend you do.

> :warning: MediaPipe does not publish API documentation (AFAIK), so it is possible that the usage described in this wiki is incorrect.

## MediaPipe API
### `CalculatorGraph`
> [mediapipe/framework/calculator_graph.h](https://github.com/google/mediapipe/blob/cf101e62a9d49a51be76836b2b8e5ba5c06b5da0/mediapipe/framework/calculator_graph.h)
> ```cpp
> // The class representing a DAG of calculator nodes.
> //
> // CalculatorGraph is the primary API for the MediaPipe Framework.
> // In general, CalculatorGraph should be used if the only thing you need
> // to do is run the graph (without pushing data in or extracting it as
> // the graph runs).
> ```

#### Initialization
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

##### GPU
To enable GPU compute, you need to set up `GpuResources`.
See [GPU Compute](#gpucompute) for more information on how to initialize `GpuResources`.

```cs
var gpuResources = GpuResources.Create().Value();
calculatorGraph.SetGpuResources(gpuResources);
```

#### Setup Output Streams
Once the initialization is done, you can run `CalculatorGraph`, but you still need to do some work to receive the output before running.\
This section shows how to configure `OutputStreamPoller`. For other options, please refer to [Advanced Topics](https://github.com/homuler/MediaPipeUnityPlugin/wiki/Advanced-Topics#getting-output-from-stream).

```cs
// Suppose the name of the output stream is `out` and the output type is `string`.
var poller = calculatorGraph.AddOutputStreamPoller<string>("out", true).Value();
```

#### Start Running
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

#### Send Input Packets
In order to actually make `CalculatorGraph` do meaningful work, you need to stream `Packet`s into the input stream.

```cs
var timestamp = new Timestamp(0);

// Suppose the name of the input stream is `in` and the input type is `string`.
calculatorGraph.AddPacketToInputStream("in", new StringPacket("Hello World!", timestamp)).AssertOk();
```

See [`Timestamp`] to know how to set up `Timestamp`.

#### Receive Output Packets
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

#### Dispose `CalculatorGraph`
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

## `Status`/`StatusOr`

## `Timestamp`

## GPU compute
If GPU compute is supported on your target platform, you can enable it.
To make use of GPU, you need to initialize `GpuResources` and set it to your `CalculatorGraph`.

```cs
var gpuResources = GpuResources.Create().Value();
calculatorGraph.SetGpuResources(gpuResources);

// `SetGpuResources` must be called before calling `StartRun`.
calculatorGraph.StartRun();
```

### `GpuResources`
You can initialize `GpuResources` using `GpuResources.Create`.
See also [mediapipe/gpu/gpu_shared_data_internal.h](https://github.com/google/mediapipe/blob/c6c80c37452d0938b1577bd1ad44ad096ca918e0/mediapipe/gpu/gpu_shared_data_internal.h).

```cs
var statusOrGpuResources = GpuResources.Create();
statusOrGpuResources.status.AssertOk(); // throws if GPU computing is not supported.

var gpuResources = statusOrGpuResources.Value();
```

When the [Graphics API](https://docs.unity3d.com/Manual/GraphicsAPIs.html) is OpenGL ES, you can share the context with MediaPipe (cf. https://google.github.io/mediapipe/framework_concepts/gpu.html#opengl-es-support).

```cs
// NOTE: The following code is a bit hackish. If you know a better way, please let us know!

using Mediapipe;
using System.Collections;
using UnityEngine;

class GpuInitializer
{
  private static IntPtr _CurrentContext = IntPtr.Zero;
  private static bool _IsContextInitialized = false;

  private delegate void PluginCallback(int eventId);

  [AOT.MonoPInvokeCallback(typeof(PluginCallback))]
  private static void GetCurrentContext(int eventId) {
    _CurrentContext = Egl.GetCurrentContext(); // This API is ported by this plugin.
    _IsContextInitialized = true;
  }

  public IEnumerator Initialize()
  {
    // You need to get the current context first.
    PluginCallback callback = GetCurrentContext;

    var fp = Marshal.GetFunctionPointerForDelegate(callback);
    GL.IssuePluginEvent(fp, 1);

    yield return new WaitUntil(() => _IsContextInitialized);

    // Call `GpuResources.Create` with the current context.
    var statusOrGpuResources = GpuResources.Create(_CurrentContext);
    // ...
  }
}
```

### `GpuBuffer`
> [mediapipe/gpu/gpu_buffer.h](https://github.com/google/mediapipe/blob/c6c80c37452d0938b1577bd1ad44ad096ca918e0/mediapipe/gpu/gpu_buffer.h)
> ```cpp
> // This class wraps a platform-specific buffer of GPU data.
> // An instance of GpuBuffer acts as an opaque reference to the underlying
> // data object.
> ```

In most cases, you don't need to use `GpuBuffer` APIs on Unity, but when Unity can share its OpenGL ES context with MediaPipe, you may want to use them for performance (see also [`GpuResources`](#gpuresources)).

```cs
// Texture texture = your_source_texture;

var glTextureName = (uint)texture.GetNativeTexturePtr();
var glBufferFormat = GpuBufferFormat.kBGRA32; // BGRA32 is the only supported format currently.
var glContext = glCalculatorHelper.GetGlContext();
var glTextureBuffer = new GlTextureBuffer(glTextureName, texture.width, texture.height,
                                          glBufferFormat, Foo.OnRelease, glContext);
var gpuBuffer = new GpuBuffer(glTextureBuffer);

class Foo
{
  // NOTE: To support IL2CPP, DeletionCallback must be static.
  [AOT.MonoPInvokeCallback(typeof(GlTextureBuffer.DeletionCallback))]
  private static void OnRelease(uint textureName, IntPtr syncTokenPtr)
  {
    if (syncTokenPtr == IntPtr.Zero)
    {
      return;
    }
    using (var glSyncToken = new GlSyncPoint(syncTokenPtr))
    {
      glSyncToken.Wait();
    }
  }
}
```

### `GlCalculatorHelper`
> [mediapipe/gpu/gl_calculator_helper.h](https://github.com/google/mediapipe/blob/c6c80c37452d0938b1577bd1ad44ad096ca918e0/mediapipe/gpu/gl_calculator_helper.h)
> ```cpp
> // Helper class that manages OpenGL contexts and operations.
> // Calculators that implement an image filter, taking one input stream of
> // frames and producing one output stream of frame, should subclass
> // GlSimpleCalculatorBase instead of using GlCalculatorHelper directly.
> // Direct use of this class is recommended for calculators that do not fit
> // that mold (e.g. calculators that combine two video streams).
> ```

This class is useful when you'd like to manipulate a `GpuBuffer` instance.

#### Initialization
```cs
var gpuResources = GpuResources.Create().Value();
var glCalculatorHelper = new GlCalculatorHelper();
glCalculatorHelper.InitializeForTest(gpuResources);
```

#### Examples
1. Convert `ImageFrame` to `GpuBuffer` and send it to your `CalculatorGraph`[^1].

   cf. [mediapipe/examples/desktop/demo_run_graph_main_gpu.cc](https://github.com/google/mediapipe/blob/c6c80c37452d0938b1577bd1ad44ad096ca918e0/mediapipe/examples/desktop/demo_run_graph_main_gpu.cc#L124-L137).

   ```cs
   var timestamp = new Timestamp(0);
   glCalculatorHelper.RunInGlContext(() => {
     var texture = glCalculatorHelper.CreateSourceTexture(imageFrame);
     var gpuBuffer = texture.GetGpuBufferFrame();

     Gl.Flush();
     texture.Release();

     return calculatorGraph.AddPacketToInputStream("in", new GpuBufferPacket(gpuBuffer, timestamp));
   });
   ```

2. Build a `GpuBuffer` instance from a `Texture`.

   See `GpuBuffer`(#gpubuffer).

[^1]: You should usually use the `ImageFrameToGpuBufferCaclulator` to do this.

# Importing to existing projects

# Loading dependent assets

# Coordinate Transformation

# Annotate images

# Logging