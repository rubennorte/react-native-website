---
id: communication-android
title: Communication between native and React Native
---

import Tabs from '@theme/Tabs'; import TabItem from '@theme/TabItem'; import constants from '@site/core/TabsConstants';

In the [Integration with Existing Apps guide](integration-with-existing-apps) and the [Native Components guide](fabric-native-components-introduction) you learn how to embed React Native in a native view and vice versa. When you mix native and React Native views, you'll eventually need to communicate between these two worlds. This article summarizes the available techniques.

## Introduction

React Native is inspired by React, so the basic idea of the information flow is similar. The flow in React is one-directional. We maintain a hierarchy of components, in which each component depends only on its parent and its own internal state. We do this with properties: data is passed from a parent to its children in a top-down manner. If an ancestor component relies on the state of its descendant, one should pass down a callback to be used by the descendant to update the ancestor.

The same concept applies to React Native. As long as you are building your application purely within the framework, you can drive your app with properties and callbacks. But when you mix React Native and native views, you need cross-language mechanisms to pass information between them.

## Properties

Properties are the most straightforward way of cross-component communication. You need a way to pass properties both from native to React Native, and from React Native to native.

### Passing properties from native to React Native

You can pass properties down to the React Native app by providing a custom implementation of `ReactActivityDelegate` in your main activity. This implementation should override `getLaunchOptions` to return a `Bundle` with the desired properties.

<Tabs groupId="android-language" queryString defaultValue={constants.defaultAndroidLanguage} values={constants.androidLanguages}>

<TabItem value="java">

```java
public class MainActivity extends ReactActivity {
  @Override
  protected ReactActivityDelegate createReactActivityDelegate() {
    return new DefaultReactActivityDelegate(this, getMainComponentName()) {
      @Override
      protected Bundle getLaunchOptions() {
        Bundle initialProperties = new Bundle();
        ArrayList<String> imageList = new ArrayList<String>(Arrays.asList(
                "https://dummyimage.com/600x400/ffffff/000000.png",
                "https://dummyimage.com/600x400/000000/ffffff.png"
        ));
        initialProperties.putStringArrayList("images", imageList);
        return initialProperties;
      }
    };
  }
}
```

</TabItem>

<TabItem value="kotlin">

```kotlin
class MainActivity : ReactActivity() {
  override fun createReactActivityDelegate(): ReactActivityDelegate {
    return object : DefaultReactActivityDelegate(this, mainComponentName) {
      override fun getLaunchOptions(): Bundle {
        val imageList = arrayListOf(
            "https://dummyimage.com/600x400/ffffff/000000.png",
            "https://dummyimage.com/600x400/000000/ffffff.png",
        )
        return Bundle().apply { putStringArrayList("images", imageList) }
      }
    }
  }
}
```

</TabItem>
</Tabs>

```tsx
import {View, Image} from 'react-native';

type Props = {
  images: string[];
};

export default function ImageBrowserApp({images}: Props) {
  return (
    <View>
      {images.map(uri => (
        <Image key={uri} source={{uri}} />
      ))}
    </View>
  );
}
```

These properties are only passed when the React Native app starts. To send data to the app after it has started, use [events](#calling-react-native-functions-from-native-events).

### Passing properties from React Native to native

To expose properties of a native view to React Native, build it as a [Fabric Native Component](fabric-native-components-introduction). You declare the props in a typed specification, Codegen generates the interfaces your view manager implements to receive them, and you can then use the component in React Native like any other component.

### Limits of properties

The main drawback of cross-language properties is that they do not support callbacks, which would allow us to handle bottom-up data bindings. Imagine you have a small React Native view that you want to be removed from the native parent view as a result of a JS action. There is no way to do that with props, as the information would need to go bottom-up.

[Turbo Native Modules](turbo-native-modules-introduction) support callbacks and promises as method arguments, but they are not intended to be passed as properties. Rather, they allow us to trigger a native action from JS, and handle the result of that action in JS.

## Other ways of cross-language interaction (events and native modules)

As stated in the previous section, using properties comes with some limitations. Sometimes properties are not enough to drive the logic of your app and you need a solution that gives more flexibility. This section covers other communication techniques available in React Native.

React Native enables you to perform cross-language function calls. You can execute custom native code from JS and vice versa. From native, you use events to schedule the execution of a handler function in JS. From JS, you directly call methods exported by native modules.

### Calling React Native functions from native (events)

There are two ways to send events from native to JavaScript:

- **Component events:** a [Fabric Native Component](fabric-native-components-introduction) declares events such as `onScriptLoaded` in its specification. The native view dispatches them, and they are delivered to the handler props of that specific component instance.
- **Module events:** a Turbo Native Module can declare typed events in its specification and emit them from native code. JavaScript code subscribes to them through the module. See [Emitting Events in Native Modules](the-new-architecture/native-modules-custom-events).

Events are powerful because they allow you to change React Native components without needing a reference to them. However, there are some pitfalls:

- As module events can be emitted from anywhere, they can introduce spaghetti-style dependencies into your project.
- If you use several instances of the same React Native component and you want to distinguish them from the perspective of a module event, you'll need to introduce identifiers and pass them along with the events. Prefer component events in that case, as they are already scoped to a component instance.
- Using events gives no guarantees about execution time, as the event is handled asynchronously on the JavaScript thread.

### Calling native functions from React Native (native modules)

Native modules are Kotlin, Java or C++ classes that are available in JS. Typically one instance of each module is created per React Native instance. They can export arbitrary functions and constants to React Native. They are covered in detail in the [Native Modules guide](turbo-native-modules-introduction).

:::warning
All native modules share the same namespace. Watch out for name collisions when creating new ones.
:::
