# Servo accessibility tree testing

## Integration testing using the `accesskit_consumer` API

The accessibility integration tests in `components/servo/tests/accessibility.rs` use a test wrapper around `Servo` to load simple web pages in Servo with accessibility enabled, and make assertions about the [`TreeUpdate`s](background.md#treeupdate) which are produced as a result.

These test can be run using `mach test-unit`:

```
./mach test-unit -p servo --test accessibility 
```

These tests typically use the [AccessKit consumer](https://docs.rs/accesskit_consumer/latest/accesskit_consumer/) API to construct a full tree from the `TreeUpdate`s produced by the `WebView` and its pipeline respectively, and then traverse the tree to locate nodes which should be present and make assertions about them.
In some tests, assertions are also made about the `TreeUpdate`s themselves.

These tests are particularly useful for checking implementation details specific to Servo and AccessKit, such as asserting that all and only changed nodes are included in `TreeUpdate`s after a DOM mutation, or checking that scrolling a page only causes direct children of scroll containers to be included in the resulting `TreeUpdate` instead of the bounds of every single descendant node being re-computed and re-sent.

These tests place a heavy emphasis on testing cases where the DOM is mutated, given the complexity of [computing changes to the accessibility tree](tree.md#incremental-updates) as a result of DOM mutations.
As a rule of thumb, at least one integration test should be added whenever a new callsite is added for [`Node::add_pending_accessibility_damage()`].

## Integrity checking in `AccessibilityTree`

If the [`expensive_accessibility_test_assertions`](https://doc.servo.org/servo_config/prefs/struct.Preferences.html#structfield.expensive_accessibility_test_assertions_enabled) preference is enabled, at the end of each accessibility tree update certain integrity checks on the tree will run:

- in [`AccessibilityTree::assert_integrity()`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#method.assert_integrity), we walk the tree beginning at the root node.
  For each node, we assert that it wasn't previously seen during the tree walk, that each node in its `child_nodes` is still in the `AccessibilityTree`'s [`nodes`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#structfield.nodes) with the correct key, that its `child_nodes` matches its AccessKit node's [`children`](https://docs.rs/accesskit/latest/accesskit/struct.Node.html#method.children) property, that its [`parent_node`](https://doc.servo.org/layout/accessibility/accessibility_node/struct.AccessibilityNode.html#structfield.parent_node) matches the node which included it in its [`child_nodes`](https://doc.servo.org/layout/accessibility/accessibility_node/struct.AccessibilityNode.html#structfield.child_nodes), and that there is no remaining dirty state on the node.
  Finally, we compare the set of the IDs of all nodes visited during the tree walk with the keys of the [`nodes`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#structfield.nodes) map, to assert that every node in the map was visited.
- in [`AccessibilityTree::drop_removed_nodes`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#method.drop_removed_nodes), we assert that any node which was removed from its parent the accessibility tree without being moved elsewhere was [rooted](tree.md#ensuring-accessibilitynodes-dont-outlive-their-corresponding-dom-nodes), and that any node which was rooted due to being removed from the DOM which was still disconnected at the time the tree was updated was also removed from the accessibility tree.

This preference is enabled by default in the [integration tests](#integration-testing-using-the-accesskit_consumer-api).
Since it will cause a panic if the integrity check fails, this will cause any test covering behaviour which triggers an integrity failure to hang, rather than fail.

## WPT tests

There are several types of [WPT tests](https://web-platform-tests.org/index.html) which we use to test our accessibility implementation.
Since WPT tests are shared between browsers, these tests can often provide coverage for features we haven't even implemented yet.

[Accessibility testing in WPT](https://github.com/web-platform-tests/interop-accessibility) is still maturing, so we can't use these tests exclusively to direct our implementation, but there is excellent coverage for [role and name computation](#webdriver-based-wpt-tests), and a growing number of [platform API-based tests](#wpt-aamtests-using-platform-accessibility-apis).

### Servo-specific WPT-style tests

`tests/wpt/mozilla/tests/accessibility-tree` contains a number of tests which use WPT's [`testharness.js`](https://web-platform-tests.org/writing-tests/testharness-api.html) along with JavaScript bindings for [`ServoTestUtils`](https://doc.servo.org/script/dom/testing/servotestutils/struct.ServoTestUtils.html) to make assertions about how many nodes had their data updated during the accessibility tree update, even if that data turned out to be unchanged, meaning the node would not be included in the eventual `TreeUpdate`.

These tests are helpful for tracking how much work is being done in each update.

### WebDriver-based WPT tests

The [WPT test suite](https://web-platform-tests.org/index.html) includes many test which use the WebDriver [Get Computed Role](https://www.w3.org/TR/webdriver2/#get-computed-role) and [Get Computed Label](https://www.w3.org/TR/webdriver2/#get-computed-label) methods.
Typically, these use the convenience methods provided by [`aria-utils.js`](https://github.com/web-platform-tests/wpt/blob/master/wai-aria/scripts/aria-utils.js); for example, many of the tests in [`html-aam`](https://wpt.fyi/results/html-aam), [`accname`](https://wpt.fyi/results/accname) and [`core-aam/role`](https://wpt.fyi/results/core-aam/role).

Servo now implements these methods to retrieve values computed in the accessibility tree, allowing these tests to reflect the implementation status for role and name computation.

> [!IMPORTANT]
> To date, we have tried to only expose a node as having a particular computed role if we also consider that role meaningful in the context of our accessibility tree implementation.
> 
> For example, we expose `<a>` nodes with an `href` attribute as having a role of `link`, because we support the `click` and `focus` actions allowing these nodes to be interacted with via assistive technology, but we don't expose an `<input>` with a `type` of `checkbox` as having a role of `checkbox`, because we don't yet support providing an accessible name for these elements via `<label>`, nor do we compute their `checked` status, nor do we have support for exposing their form association or performing form submission.
>
> See [#46241](https://github.com/servo/servo/issues/46241) and sub-issues for more discussion.

### WPT aamtests using platform accessibility APIs

> [!NOTE]
> Support for these tests is a work in progress.
> See [#43993](https://github.com/servo/servo/issues/43993).

[WPT aamtests](https://web-platform-tests.org/writing-tests/aamtest.html) query the browser using the same platform-specific accessibility APIs used by assistive technology.
This allows WPT authors to write tests which check that browsers expose the correct information to assistive technology.
Also, these tests can test that any data or events an assistive technology on supported platforms may rely on is provided by the browser, where WebDriver-based tests can only test whatever data can be requested via WebDriver.

## Accessibility tree logging

The accessibility tree can be logged by passing a `-Z accessibility-tree` argument to `mach run`, or setting the `SERVO_DIAGNOSTICS` environment variable to include `accessibility-tree`.

> [!NOTE]
> In order to see accessibility tree diagnostics when running servoshell, accessibility must be [activated](servoshell.md#activating-and-deactivating-accessibility), typically by running an assistive technology such as a screen reader.

This will print a text representation of the full accessibility tree on each accessibility tree update.
For example, this might be the accessibility tree printed for `about://blank`:

```
┌ Accessibility Tree
│  ├─ #0: RootWebArea
│  │         bounds: Rect { x0: 0.0, y0: 0.0, x1: 1024.0, y1: 686.0 }
│  │         children: [#1]
│  │  ├─ #1: GenericContainer (html_tag: "html")
│  │  │         bounds: Rect { x0: 0.0, y0: 0.0, x1: 1024.0, y1: 686.0 }
│  │  │         children: [#2, #3]
│  │  │  ├─ [hidden] #2: GenericContainer (html_tag: "head")
│  │  │  └─ #3: GenericContainer (html_tag: "body")
│  │  │  │         bounds: Rect { x0: 8.0, y0: 8.0, x1: 1016.0, y1: 678.0 }
```
