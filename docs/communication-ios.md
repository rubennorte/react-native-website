---
id: communication-ios
title: Communication between native and React Native
---

In the [Integration with Existing Apps guide](integration-with-existing-apps) and the [Native Components guide](fabric-native-components-introduction) you learn how to embed React Native in a native view and vice versa. When you mix native and React Native views, you'll eventually need to communicate between these two worlds. This article summarizes the available techniques.

## Introduction

React Native is inspired by React, so the basic idea of the information flow is similar. The flow in React is one-directional. We maintain a hierarchy of components, in which each component depends only on its parent and its own internal state. We do this with properties: data is passed from a parent to its children in a top-down manner. If an ancestor component relies on the state of its descendant, one should pass down a callback to be used by the descendant to update the ancestor.

The same concept applies to React Native. As long as you are building your application purely within the framework, you can drive your app with properties and callbacks. But when you mix React Native and native views, you need cross-language mechanisms to pass information between them.

## Properties

Properties are the most straightforward way of cross-component communication. You need a way to pass properties both from native to React Native, and from React Native to native.

### Passing properties from native to React Native

To embed a React Native app in a native view, use the `rootViewFactory` of your `RCTReactNativeFactory`. Its `viewWithModuleName:initialProperties:` method returns a `UIView` that renders the React Native app.

The `initialProperties` parameter has to be an instance of `NSDictionary`. The dictionary is converted into a JavaScript object that the top-level JS component receives as props.

```objectivec
NSArray *imageList = @[@"https://dummyimage.com/600x400/ffffff/000000.png",
                       @"https://dummyimage.com/600x400/000000/ffffff.png"];

NSDictionary *props = @{@"images" : imageList};

UIView *rootView = [reactNativeFactory.rootViewFactory viewWithModuleName:@"ImageBrowserApp"
                                                        initialProperties:props];
```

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

The returned view is an `RCTSurfaceHostingProxyRootView`, which provides a read-write `appProperties` property. After `appProperties` is set, the React Native app is re-rendered with the new properties.

```objectivec
#import <React/RCTSurfaceHostingProxyRootView.h>

NSArray *imageList = @[@"https://dummyimage.com/600x400/ff0000/000000.png",
                       @"https://dummyimage.com/600x400/ffffff/ff0000.png"];

((RCTSurfaceHostingProxyRootView *)rootView).appProperties = @{@"images" : imageList};
```

It is fine to update properties at any time. However, updates have to be performed on the main thread.

There is no way to update only a few properties at a time. Setting `appProperties` replaces all of the properties, so build this into your own wrapper if you need it.

### Passing properties from React Native to native

To expose properties of a native view to React Native, build it as a [Fabric Native Component](fabric-native-components-introduction). You declare the props in a typed specification, Codegen generates the native code that receives them, and you can then use the component in React Native like any other component.

### Limits of properties

The main drawback of cross-language properties is that they do not support callbacks, which would allow us to handle bottom-up data bindings. Imagine you have a small React Native view that you want to be removed from the native parent view as a result of a JS action. There is no way to do that with props, as the information would need to go bottom-up.

[Turbo Native Modules](turbo-native-modules-introduction) support callbacks and promises as method arguments, but they are not intended to be passed as properties. Rather, they allow us to trigger a native action from JS, and handle the result of that action in JS.

## Other ways of cross-language interaction (events and native modules)

As stated in the previous section, using properties comes with some limitations. Sometimes properties are not enough to drive the logic of your app and you need a solution that gives more flexibility. This section covers other communication techniques available in React Native.

React Native enables you to perform cross-language function calls. You can execute custom native code from JS and vice versa. From native, you use events to schedule the execution of a handler function in JS. From JS, you directly call methods exported by native modules.

### Calling React Native functions from native (events)

There are two ways to send events from native to JavaScript:

- **Component events:** a [Fabric Native Component](fabric-native-components-introduction) declares events such as `onScriptLoaded` in its specification. The native view emits them through its generated event emitter, and they are delivered to the handler props of that specific component instance.
- **Module events:** a Turbo Native Module can declare typed events in its specification and emit them from native code. JavaScript code subscribes to them through the module. See [Emitting Events in Native Modules](the-new-architecture/native-modules-custom-events).

Events are powerful because they allow you to change React Native components without needing a reference to them. However, there are some pitfalls:

- As module events can be emitted from anywhere, they can introduce spaghetti-style dependencies into your project.
- If you use several instances of the same React Native component and you want to distinguish them from the perspective of a module event, you'll need to introduce identifiers and pass them along with the events. Prefer component events in that case, as they are already scoped to a component instance.
- Using events gives no guarantees about execution time, as the event is handled asynchronously on the JavaScript thread.

### Calling native functions from React Native (native modules)

Native modules are Objective-C, Swift or C++ classes that are available in JS. Typically one instance of each module is created per React Native instance. They can export arbitrary functions and constants to React Native. They are covered in detail in the [Native Modules guide](turbo-native-modules-introduction).

The fact that native modules are singletons limits the mechanism in the context of embedding. Let's say we have a React Native component embedded in a native view and we want to update the native parent view. Using a native module, we would export a function that not only takes the expected arguments, but also an identifier of the parent native view. The identifier would be used to retrieve a reference to the parent view to update. That means we would need to keep a mapping from identifiers to native views in the module.

Native modules can also be used to expose existing native libraries to JS. The [Geolocation library](https://github.com/michalchudziak/react-native-geolocation) is a living example of the idea.

:::caution
All native modules share the same namespace. Watch out for name collisions when creating new ones.
:::

## Layout computation flow

When integrating native and React Native, you also need a way to consolidate two different layout systems. This section covers common layout problems and provides a brief description of mechanisms to address them.

### Layout of a native component embedded in React Native

A [Fabric Native Component](fabric-native-components-introduction) is laid out by React Native like any other component, so most style and size attributes will work like you would expect out of the box.

### Layout of a React Native component embedded in native

#### React Native content with fixed size

The general scenario is when you have a React Native app with a fixed size, which is known to the native side. In particular, a full-screen React Native view falls into this case. If you want a smaller root view, you can explicitly set the root view's frame.

For instance, to make a React Native app 200 (logical) pixels high, and the hosting view's width wide, you could do:

```objectivec title='SomeViewController.m'
- (void)viewDidLoad
{
  [...]
  UIView *rootView = [self.reactNativeFactory.rootViewFactory viewWithModuleName:appName
                                                               initialProperties:props];
  rootView.frame = CGRectMake(0, 0, self.view.frame.size.width, 200);
  [self.view addSubview:rootView];
}
```

When you have a fixed size root view, you need to respect its bounds on the JS side. In other words, you need to ensure that the React Native content can be contained within the fixed-size root view. The easiest way to ensure this is to use Flexbox layout. If you use absolute positioning, and React components are visible outside the root view's bounds, you'll get overlap with native views, causing some features to behave unexpectedly. For instance, `Pressable` will not respond to touches outside the root view's bounds.

It's fine to update the root view's size dynamically by re-setting its frame property. React Native will take care of the content's layout.

#### React Native content with flexible size

In some cases you'd like to render content of initially unknown size. Let's say the size will be defined dynamically in JS. There are two solutions to this problem.

1. You can wrap your React Native view in a `ScrollView` component. This guarantees that your content will always be available and it won't overlap with native views.
2. React Native allows you to determine, in JS, the size of the React Native app and provide it to the owner of the hosting root view. The owner is then responsible for re-laying out the subviews and keeping the UI consistent. You achieve this with the root view's size flexibility modes.

`RCTSurfaceHostingProxyRootView` supports 4 different size flexibility modes:

```objectivec title='RCTRootView.h'
typedef NS_ENUM(NSInteger, RCTRootViewSizeFlexibility) {
  RCTRootViewSizeFlexibilityNone = 0,
  RCTRootViewSizeFlexibilityWidth = 1 << 0,
  RCTRootViewSizeFlexibilityHeight = 1 << 1,
  RCTRootViewSizeFlexibilityWidthAndHeight = RCTRootViewSizeFlexibilityWidth | RCTRootViewSizeFlexibilityHeight,
};
```

`RCTRootViewSizeFlexibilityNone` is the default value, which makes a root view's size fixed (but it can still be updated by setting its frame). The other three modes allow you to track React Native content's size updates. For instance, setting the mode to `RCTRootViewSizeFlexibilityHeight` will cause React Native to measure the content's height and pass that information back to the root view's delegate. An arbitrary action can be performed within the delegate, including setting the root view's frame, so the content fits. The delegate is called only when the size of the content has changed.

:::caution
Making a dimension flexible in both JS and native leads to undefined behavior. For example, don't make a top-level React component's width flexible (with `flexbox`) while you're using `RCTRootViewSizeFlexibilityWidth` on the hosting root view.
:::

Let's look at an example.

```objectivec title='FlexibleSizeExampleView.m'
#import <React/RCTRootViewDelegate.h>
#import <React/RCTSurfaceHostingProxyRootView.h>

- (instancetype)initWithFrame:(CGRect)frame
{
  [...]

  _rootView = (RCTSurfaceHostingProxyRootView *)
      [reactNativeFactory.rootViewFactory viewWithModuleName:@"FlexibilityExampleApp"
                                           initialProperties:@{}];

  _rootView.delegate = self;
  _rootView.sizeFlexibility = RCTRootViewSizeFlexibilityHeight;
  _rootView.frame = CGRectMake(0, 0, self.frame.size.width, 0);
}

#pragma mark - RCTRootViewDelegate
- (void)rootViewDidChangeIntrinsicSize:(RCTRootView *)rootView
{
  CGRect newFrame = _rootView.frame;
  newFrame.size = _rootView.intrinsicContentSize;

  _rootView.frame = newFrame;
}
```

In the example we have a `FlexibleSizeExampleView` view that holds a root view. We create the root view, initialize it and set the delegate. The delegate will handle size updates. Then, we set the root view's size flexibility to `RCTRootViewSizeFlexibilityHeight`, which means that the `rootViewDidChangeIntrinsicSize:` method will be called every time the React Native content changes its height. Finally, we set the root view's width and position. Note that we set its height as well, but it has no effect as we made the height React Native-dependent.

It's fine to change the root view's size flexibility mode dynamically. Changing the flexibility mode of a root view will schedule a layout recalculation, and the delegate's `rootViewDidChangeIntrinsicSize:` method will be called once the content size is known.
