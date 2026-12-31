# Servoshell accessibility tree integration

## Servoshell UI accessibility

Servoshell is based on [egui](https://www.egui.rs/), which has built-in [support for accessibility](https://github.com/emilk/egui#what-about-accessibility-such-as-screen-readers) using AccessKit.
Servoshell UI components are typically generic egui widgets such as buttons and text fields, which have their accessibility information populated by egui.

## Activating and deactivating accessibility

Servoshell receives application events from [winit](https://docs.rs/winit/latest/winit/) via [egui-winit](https://docs.rs/egui-winit/latest/egui_winit/), including [accesskit_winit](https://docs.rs/accesskit_winit/latest/accesskit_winit/) events.
These events are sent to [`HeadedWindow`](https://doc.servo.org/servoshell/desktop/headed_window/struct.HeadedWindow.html#method.handle_winit_app_event), which handles the AccessKit events:

- When an assistive technology starts running, or when the application starts if assistive technology is already running, the [`InitialTreeRequested`](https://docs.rs/accesskit_winit/latest/accesskit_winit/enum.WindowEvent.html#variant.InitialTreeRequested) event fires.
  [`RunningAppState::set_accessibility_active()`](https://doc.servo.org/servoshell/running_app_state/struct.RunningAppState.html#method.set_accessibility_active) handles this by calling [`set_accessibility_active(true)`](https://doc.servo.org/servoshell/window/struct.ServoShellWindow.html#method.set_accessibility_active) on each of its windows.
  These, in turn, [activate accessibility](for-embedders.md#activating-accessibility-for-a-webview) for each of their WebViews.
  Each WebView will then:
  - activate accessibility for its document(s)/pipeline(s), 
  - generate an initial `TreeUpdate` for its [own trivial tree](webview-internals.md#webview-subtree), and
  - [forward](#forwarding-treeupdates-from-webviews-and-pipelines) the initial `TreeUpdate` for its document(s)/pipeline(s).
- When assistive technology stops, the [`AccessibilityDeactivated`](https://docs.rs/accesskit_winit/latest/accesskit_winit/enum.WindowEvent.html#variant.AccessibilityDeactivated) event fires.
  This is also handled via `RunningAppState::set_accessibility_active()`, `ServoShellWindow::set_accessibility_active()` and `WebView::set_accessibility_active()`.
  This results in accessibility being deactivated in all Servo pipelines, so no further `TreeUpdate`s will be produced.
- When an action is requested by a user via assistive technology, the [`ActionRequested`](https://docs.rs/accesskit_winit/latest/accesskit_winit/enum.WindowEvent.html#variant.ActionRequested) event fires, including the [`ActionRequest`](https://docs.rs/accesskit/latest/accesskit/struct.ActionRequest.html) produced by the AccessKit adapter from the data provided via the native accessibility API. 
  See [Forwarding `ActionRequest`s from servoshell](#forwarding-actionrequests-from-servoshell).


## Grafting Servo AccessKit trees into servoshell

Typically, applications such as servoshell need to expose a single, unified accessibility tree to assistive technology.
We do this in servoshell by [grafting](background.md#subtrees) each [WebView's tree](webview-internals#webview-subtree) into the top-level tree created by egui.

On each [frame](https://docs.rs/egui/latest/egui/#understanding-immediate-mode), we create a [`WebViewWidget`](https://doc.servo.org/servoshell/desktop/webview_widget/struct.WebViewWidget.html) for each active WebView.
This simple widget creates an AccessKit [graft node](background.md#subtrees) for its corresponding WebView, ensuring that tree updates from the webview can safely be passed through to the AccessKit adapter for the application.

<img alt="Diagram showing the way trees are connected to form the full tree for the servoshell application. At the top, the servoshell application has a simple tree with nodes for UI elements, and four graft nodes provided by WebViewWidgets. Below that, four Tab/Webviews each have a trivial tree consisting of a root node and a graft node, and below that are four Document/Pipelines each of which has a simple tree. Each graft node is connected to the tree it grafts with a dotted line; for example, one graft node in the servoshell application's tree is connected to the root node of a Tab/Webview, which in turn has a graft node which is connected to the root node of a Document/Pipeline's tree." src="../../images/servoshell-full-accessibility-tree.svg">

## Managing focus between servoshell and the active WebView

`WebViewWidget` also plays in important role in allowing focus to be moved between servoshell's GUI and focusable elements in the active WebView. 
On each frame where the egui UI is recreated, each `WebViewWidget` checks whether it can take focus and, if so, makes the area of the application corresponding to the WebView available to be focused in egui's focus order via clicking in that area or via sequential focus navigation through the egui UI elements.

A `WebViewWidget` can take focus if:
- the servoshell application itself has system focus, and
- the `WebViewWidget` represents the currently active WebView for the application, and
- if accessibility is active, the initial `TreeUpdate` for the WebView has been received and sent to the AccessKit adapter.

The last point is important because AccessKit will panic if a graft node becomes the focused node for its tree before the tree it grafts has been sent to the adapter.

> [!NOTE]
> At time of writing, focus can be moved into web content from servoshell ui using the keyboard, but can't be moved back out. ([#51244](https://github.com/servo/servo/issues/51244))

## Forwarding `TreeUpdate`s from servo to servoshell

Once accessibility is activated for any given `WebView`, it will begin sending `TreeUpdate`s for itself and the `Pipeline`(s) for its active document(s) to its `WebViewDelegate`. 
(See [Webview accessibility internals](webview-internals.md#accessibility-activation) for more information on that process.)

In servoshell, `WebViewDelegate` is implemented by [`RunningAppState`](https://doc.servo.org/servoshell/running_app_state/struct.RunningAppState.html#method.notify_accessibility_tree_update).
`RunningAppState` handles a `TreeUpdate` by handing it off to the [`PlatformWindow`](https://doc.servo.org/servoshell/window/trait.PlatformWindow.html#method.notify_accessibility_tree_update).
When not running in headless mode, this results in the `TreeUpdate` being forwarded to the window's [`Gui`](https://doc.servo.org/servoshell/desktop/gui/struct.Gui.html#method.notify_accessibility_tree_update), where it is [queued](https://doc.servo.org/servoshell/desktop/gui/struct.Gui.html#structfield.pending_accesskit_updates) and sent to the AccessKit adapter provided by egui-winit _after_ the [graft nodes](#grafting-servo-accesskit-trees-into-servoshell) have been created.

## Forwarding `ActionRequest`s from servoshell to servo

AccessKit [`ActionRequest`](https://docs.rs/accesskit/latest/accesskit/struct.ActionRequest.html)s include a `TreeId` and `NodeId` to allow locating the target node across multiple nested trees.

For `ActionRequest`s with a `TreeId` equal to [`TreeId::ROOT`](https://docs.rs/accesskit/latest/accesskit/struct.TreeId.html#associatedconstant.ROOT), servoshell can assume the action was handled by egui-winit, and ignore it.

Otherwise, the action can simply be [forwarded to servo](for-embedders.md#forwarding-actionrequests-to-servo).