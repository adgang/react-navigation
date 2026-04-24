 Symptom (what you see)

  1. At runtime, NavigationProvider from @react-navigation/native is not a component — e.g. typeof NavigationProvider === "undefined" (or you otherwise end up trying to render undefined as a React
     element).


  2. Crash / redbox when the native stack mounts, commonly along the lines of:
    • “Element type is invalid: expected a string (or class/function) but got: undefined”
    • Often pointing at SceneView / NativeStackView inside @react-navigation/native-stack, because that code path expects a real NavigationProvider from @react-navigation/native and receives
      undefined instead.


  3. Contrast: the same symbol imported from @react-navigation/core can still be a function — i.e. the “core” copy looks fine while the “native” barrel path is broken in that bundle.




Usual stacktrace:

Element type is invalid: expected a string (or class/function) … but got: undefined
