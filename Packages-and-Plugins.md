List all Packages and Plugins we are using on project to keep tracking on it.

# Github

<details>
<summary>Entitas</summary>
"Entitas is a super fast Entity Component System Framework (ECS) specifically made for C# and Unity. Internal caching and blazing fast component access makes it second to none. Several design decisions have been made to work optimal in a garbage collected environment and to go easy on the garbage collector. Entitas comes with an optional code generator which radically reduces the amount of code you have to write and makes your code read like well written prose."
</details> 

- To gen code by command:
    * On mac: mono Jenny/Jenny.exe gen
    * On windown: Jenny/Jenny.exe gen
- To gen enable server to gen code by command:
    * On mac: mono Jenny/Jenny.exe server
    * On windown: Jenny/Jenny.exe server
- https://github.com/sschmid/Entitas-CSharp


<details>
<summary>Zenject 6.x</summary>
"Zenject is a lightweight highly performant dependency injection framework built specifically to target Unity 3D (however it can be used outside of Unity as well). It can be used to turn your application into a collection of loosely coupled parts with highly segmented responsibilities. Zenject can then glue the parts together in many different configurations to allow you to easily write, re-use, refactor and test your code in a scalable and extremely flexible way."
</details> 

- https://github.com/modesttree/Zenject

- https://assetstore.unity.com/packages/tools/utilities/extenject-dependency-injection-ioc-157735

<details>
<summary>UniTask</summary>
"Provides an efficient allocation free async/await integration for Unity.

* Struct based UniTask<T> and custom AsyncMethodBuilder to achieve zero allocation
* Makes all Unity AsyncOperations and Coroutines awaitable
* PlayerLoop based task(UniTask.Yield, UniTask.Delay, UniTask.DelayFrame, etc..) that enable replacing all coroutine operations
* MonoBehaviour Message Events and uGUI Events as awaitable/async-enumerable
* Runs completely on Unity's PlayerLoop so doesn't use threads and runs on WebGL, wasm, etc.
* Asynchronous LINQ, with Channel and AsyncReactiveProperty
* TaskTracker window to prevent memory leaks
* Highly compatible behaviour with Task/ValueTask/IValueTaskSource"
</details>

- https://github.com/Cysharp/UniTask

<details>
<summary>UniRx</summary>
"UniRx (Reactive Extensions for Unity) is a reimplementation of the .NET Reactive Extensions. The Official Rx implementation is great but doesn't work on Unity and has issues with iOS IL2CPP compatibility. This library fixes those issues and adds some specific utilities for Unity. Supported platforms are PC/Mac/Android/iOS/WebGL/WindowsStore/etc and the library."
</details> 

- https://github.com/neuecc/UniRx

NugetManager: https://github.com/GlitchEnzo/NuGetForUnity

UI Effect : https://github.com/mob-sakai/UIEffect

UI Particle: https://github.com/mob-sakai/ParticleEffectForUGUI

UI Extension: https://github.com/JohannesDeml/unity-ui-extensions

<details>
<summary>UIEffect</summary>
"Let's decorate your UI with effects! You can control parameters as you like from the script as well as inspector. AnimationClip is supported as a matter of course!"
</details> 

- https://github.com/mob-sakai/UIEffect

# Unity Asset
<details>
<summary>Best HTTP/2</summary>
"If you want a plugin that supports request customization for REST, WebSocket, Socket.IO, SignalR, SignalR Core, Server-Sent Events (and much more) over HTTP/2 out of the box, with regular updates and outsta"
</details>

- https://assetstore.unity.com/packages/tools/network/best-http-2-155981

<details>
<summary>Optimize ScrollView Adapter</summary>
</details>

- https://assetstore.unity.com/packages/tools/gui/optimized-scrollview-adapter-68436

<details>
<summary>Odin</summary>
Odin puts your Unity workflow on steroids, making it easy to build powerful and advanced user-friendly editors for you and your entire team.
</details>

- https://assetstore.unity.com/packages/tools/utilities/odin-inspector-and-serializer-89041


<details>
<summary>I2 Localazation</summary>
This is currently the most complete localization system available for Unity.
</details>

- https://assetstore.unity.com/packages/tools/localization/i2-localization-14884

<details>
<summary>Master Audio AAA Sound</summary>
"Master Audio gives tremendous ease of use, speed, power and flexibility far beyond any contender"
</details>

- https://assetstore.unity.com/packages/tools/audio/master-audio-aaa-sound-5607

<details>
<summary>Google Sheet To Unity</summary>
Google Sheets To Unity is a tool to allow developers to connect google sheets with unity to both import and export data without leaving the editor.
</details>

- https://assetstore.unity.com/packages/tools/utilities/google-sheets-to-unity-73410#description



# Nuget
<details>
<summary>Sylvan.Data.Csv</summary>
Sylvan.Data.Csv is a high-performance .NET library for reading and writing CSV data files. Of the [many CSV libraries that I've benchmarked](https://github.com/MarkPflug/Benchmarks) it is the fastest. It has also been [independently benchmarked](https://www.joelverhagen.com/blog/2020/12/fastest-net-csv-parsers) among an extensive collection of .NET CSV libraries.

In addition to being fast, it also offers a complete CSV implementation with an intuitive API. It supports headers, custom delimiters, quoted fields with delimiters and new lines, escapes, etc. The primary class, CsvDataReader, derives from System.Data.Common.DbDataReader, and so provides a familiar API for anyone who's worked with ADO.NET, and allows it to interoperate easily with other common libraries.
</details>

- https://github.com/MarkPflug/Sylvan/blob/main/docs/Csv/Sylvan.Data.Csv.md

<details>
<summary>mathparser</summary>
"rich built-in library of operators, constants, math functions;
user defined: arguments, functions, recursive functions and general recursion (direct / indirect);
grammar and internal syntax checking;"
</details>

- http://mathparser.org/
