# Generating accessibility trees for web content: `layout::accessibility_tree`

We generate and update the accessibility tree for a single pipeline (i.e. a single web page being rendered) as part of the [reflow](https://doc.servo.org/layout_api/trait.Layout.html#tymethod.reflow) routine.
This allows us to ensure that all layout information is up to date before updating the accessibility tree, that the tree is updated whenever any DOM mutations and/or style recalculations have occurred, and that DOM mutations are prevented from occurring while the tree is being updated.

The logic for generating and updating the accessibility tree lives in [`layout::accessibility`](https://doc.servo.org/layout/accessibility/index.html).
This module includes:
- [`AccessibilityTree`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html), representing the current state of the accessibility tree and the logic to update the tree based on the current document state;
- [`AccessibilityUpdate`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityUpdate.html), representing the in-progress update pass, and yielding the `TreeUpdate` when the update is complete;
- [`AccessibilityNode`](https://doc.servo.org/layout/accessibility/accessibility_node/struct.AccessibilityNode.html), representing a single node in the accessibility tree and the logic to update it based on its corresponding DOM node.

Our aspirational goal is to make updating the accessibility tree fast enough that users won't notice any performance degradation when accessibility is active.

The accessibility tree lives in the `layout` crate because accessibility tree building depends on both the DOM tree (which is accessible in `layout` via the [`LayoutDom`](https://doc.servo.org/script/dom/bindings/root/struct.LayoutDom.html) APIs), and the outputs of layout.

## Activating accessibility for a pipeline

When the ScriptThread receives the `ScriptThreadMessage::SetAccessibilityActive` message for a pipeline, it locates the Document for that pipeline, and calls the [`set_accessibility_active()`](https://doc.servo.org/layout_api/trait.Layout.html#tymethod.set_accessibility_active) method on its `LayoutThread`.

This causes the `LayoutThread` to:
- toggle its [`accessibility_active`](https://doc.servo.org/layout/layout_impl/struct.LayoutThread.html#structfield.accessibility_active) flag,
- create an instance of [`AccessibilityTree`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html) which is stored in its [`accessibility_tree`](https://doc.servo.org/layout/layout_impl/struct.LayoutThread.html#structfield.accessibility_tree) field, and
- set its [`force_accessibility_update_if_active`](https://doc.servo.org/layout/layout_impl/struct.LayoutThread.html#structfield.force_accessibility_update_if_active) flag, which marks it as needing the accessibility tree to be updated in the next reflow.

Even if no reflow is otherwise required, setting the `force_accessibility_update_if_active` flag will ensure a rendering update occurs, as it is checked in Document's [`needs_rendering_update()`](https://doc.servo.org/script/dom/document/document/struct.Document.html#method.needs_rendering_update) method, and LayoutThread's [`can_skip_reflow_request_entirely()`](https://doc.servo.org/layout/layout_impl/struct.LayoutThread.html#method.can_skip_reflow_request_entirely) method.

For example, if you loaded a static web page in `servoshell`, waited until the load and rendering the page were complete, and then started an assistive technology to [activate accessibility](servoshell.md#activating-and-deactivating-accessibility), this would ensure that layout would run even though there would otherwise be no reason to run layout.
That ensures the accessibility tree will be populated regardless of whether a layout is required otherwise.

When the next reflow occurs, if the LayoutThread's `accessibility_tree` exists, the accessibility tree update occurs as a phase after all the other phases in [`handle_reflow()`](https://doc.servo.org/layout/layout_impl/struct.LayoutThread.html#method.handle_reflow).
This primarily consists of calling the [`update_tree()`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#method.update_tree) method on `AccessibilityTree`, which returns an [`accesskit::TreeUpdate`](https://doc.servo.org/accesskit/struct.TreeUpdate.html).

The `TreeUpdate` is emitted back to the embedder via [`EmbedderMessage::AccessibilityTreeUpdate`](https://doc.servo.org/servo/enum.EmbedderMsg.html#variant.AccessibilityTreeUpdate), where the `WebView` can forward it to the embedding application via [`WebViewDelegate::notify_accessibility_tree_update()`](https://doc.servo.org/servo/trait.WebViewDelegate.html#method.notify_accessibility_tree_update). (See [WebView accessibility internals](webview-internals.md) for more information on how `TreeUpdate`s are processed in `WebView`.)

## `AccessibilityTree`

[`AccessibilityTree`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html) represents the state of the accessibility tree as of the last reflow for a particular Document, and encapsulates the logic to update the tree based on the current document state and produce an `accesskit::TreeUpdate` which can be forwarded to embedders.

### Updating the tree: `AccessibilityTree::update_tree()`

Each time a reflow occurs, `LayoutThread` will run its [`needs_accessibility_update()`](https://doc.servo.org/layout_api/trait.Layout.html#tymethod.needs_accessibility_update) method, and if it returns `true` will call the [`update_tree()`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#method.update_tree) method on its [`accessibility_tree`](https://doc.servo.org/layout/layout_impl/struct.LayoutThread.html#structfield.accessibility_tree).

`update_tree()` creates a new [`AccessibilityUpdate`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityUpdate.html) to track data relating to the update pass, updates its [`root_node_id`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#structfield.root_node_id) if necessary, and then updates itself based on data from the DOM.

### `AccessibilityUpdate`

Methods in `AccessibilityTree` and `AccessibilityNode` which can result in mutations of the accessibility tree, such as [`AccessibilityTree::get_or_create_node()`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#method.get_or_create_node) and [`AccessibilityNode::update_subtree()`](https://doc.servo.org/layout/accessibility/accessibility_node/struct.AccessibilityNode.html#method.update_subtree), take an `AccessibilityUpdate` in order to track what changes were made.

If an `AccessibilityNode` is changed in any way, it is added to the `AccessibilityUpdate`'s [`changed_nodes`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityUpdate.html#structfield.changed_nodes) set.
This set is used to produce the `accesskit::TreeUpdate` when the `AccessibilityUpdate` is [finalized](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityUpdate.html#method.finalize).

### Initial tree construction

The first time [`update_tree`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#method.update_tree) is called on the accessibility tree, its [`nodes`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#structfield.nodes) map is empty and needs to be populated from the DOM tree.
This will produce an initial `accesskit::TreeUpdate` to populate the tree on the AccessKit side.

[`ensure_root_node()`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#method.ensure_root_node) will create the root node for the accessibility tree based on the root DOM node.
Since the root node is newly created, its corresponding DOM node gets pushed into the `damage_from_dom` structure with [`AccessibilityDamage::all()`](https://doc.servo.org/layout_api/accessibility/struct.AccessibilityDamage.html#method.all), ensuring it will be completely populated from the DOM tree, including populating its children.

[`apply_changes_from_dom_tree()`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#method.apply_changes_from_dom_tree) takes the `damage_from_dom` structure with the root DOM node marked as having all damage bits set.
This method will then call into [`AccessibilityNode::update_subtree()`](https://doc.servo.org/layout/accessibility/accessibility_node/struct.AccessibilityNode.html#method.update_subtree) for the root node, recursively populating the full accessibility tree.

After the tree has been populated, `AccessibilityTree` can determine the `NodeId` for the focused DOM node and update bounds transformations based on scroll offsets.

Finally, after the tree is fully populated, the `AccessibilityUpdate` is [`finalize()`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityUpdate.html#method.finalize)d, producing the [initial `TreeUpdate`](background.md#treeupdate) for the tree.

### Incremental updates

Calls to [`update_tree()`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#method.update_tree) after the tree has been populated for the first time follow the same basic flow, but with differences resulting from the tree already being populated.

Typically, calls to `ensure_root_node()` after the tree has been populated will essentially be a no-op, since there will already be a node associated with the root DOM node.

The `damage_from_dom` argument to `update_tree()` should now be populated with `AccessibilityDamage` values.
These are collected in between reflows on the Document's [`AccessibilityData`](https://doc.servo.org/script/dom/document/accessibility_data/struct.AccessibilityData.html), and passed in to the reflow method via [`ReflowRequest`](https://doc.servo.org/layout_api/struct.ReflowRequest.html#structfield.accessibility_damage).

The `damage_from_dom` structure is passed (as previously) to [`apply_changes_from_dom_tree()`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#method.apply_changes_from_dom_tree), where it now allows us to update only nodes whose corresponding DOM nodes have changed since the last tree update, and avoid running expensive logic like [`AccessibilityNode::update_children_from_dom_node()`](https://doc.servo.org/layout/accessibility/accessibility_node/struct.AccessibilityNode.html#method.update_children_from_dom_node) unnecessarily.
Any nodes which have been added to the DOM tree since the last accessibility update will be picked up due to a parent node having a [`Children`](https://doc.servo.org/layout_api/struct.AccessibilityDamage.html#associatedconstant.Children) damage value; from there, any new nodes will be populated recursively the same way the root node is in the initial update.

### Dropping nodes from the `AccessibilityTree`: `TreeChange`

Once the tree update is complete, any `AccessibilityNode` which is no longer in the tree is dropped.
This happens in the [`AccessibilityTree::drop_removed_nodes()`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#method.drop_removed_nodes) method, which consumes parts of the `AccessibilityUpdate` during `finalize()`.
`drop_removed_nodes()` is called at the end of the update so that we can distinguish between a node which has been removed from its parent node because it was moved elsewhere in the tree, and a node which has been removed from the tree altogether.

We determine which nodes to drop using the `AccessibilityUpdate`'s [`tree_changes`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityUpdate.html#structfield.tree_changes) map, which tracks what nodes have been added to, removed from and moved within the tree during the current update pass.

Tree changes are determined based on updates to parent nodes:
- If a DOM node has a child which hasn't yet been added to the tree, that node will be created when [`get_or_create_node()`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#method.get_or_create_node) is called, and it will be tracked as [`TreeChange::New`](https://doc.servo.org/layout/accessibility/accessibility_tree/enum.TreeChange.html#variant.New)
    - A node which is `New` in a particular update can never be `Moved` or `Removed` in the same update.
- If a DOM node has a child which was previously the child of a different node, the child node will be tracked as [`TreeChange::PendingMove`](https://doc.servo.org/layout/accessibility/accessibility_tree/enum.TreeChange.html#variant.PendingMove), or `Moved` if it was previously tracked as `Removed`.
- If a DOM node *no longer* has a child which it had previously, that child node will be tracked as [`TreeChange::Removed`](https://doc.servo.org/layout/accessibility/accessibility_tree/enum.TreeChange.html#variant.Removed), or `Moved` if it was previously tracked as `PendingMove`.

For a node to be tracked as [`Moved`](https://doc.servo.org/layout/accessibility/accessibility_tree/enum.TreeChange.html#variant.Moved), it must be both removed from its old parent and added to its new parent in the same update pass, in either order.

When [`tree_changes`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityUpdate.html#structfield.tree_changes) is processed by [`AccessibilityTree::drop_removed_nodes()`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#method.drop_removed_nodes) during [finalization](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityUpdate.html#method.finalize), any nodes in the subtree of a node with `Removed` status will be dropped from the tree's [`nodes`](https://doc.servo.org/layout/accessibility/accessibility_tree/struct.AccessibilityTree.html#structfield.nodes).
Any nodes which still have a `PendingMove` status at this point will cause a panic, as this would mean that they have been added to their new parent without being removed from their old parent.

## Handling actions from assistive technology

If an [`ActionRequest`](https://docs.rs/accesskit/latest/accesskit/struct.ActionRequest.html) is [forwarded](for-embedders.md#forwarding-actionrequests-to-servo) from an embedder (for example, [servoshell](servoshell.md#forwarding-actionrequests-from-servoshell-to-servo)), it is added to the `LayoutThread`'s [`pending_accessibility_actions`](https://doc.servo.org/layout/layout_impl/struct.LayoutThread.html#structfield.pending_accessibility_actions) list.
This list is drained and passed in to the accessibility tree on the next reflow.
If the list is non-empty, it will cause [`needs_accessibility_update()`](https://doc.servo.org/layout_api/trait.Layout.html#tymethod.needs_accessibility_update) to return `true`, forcing reflow and the accessibility tree update to run even they otherwise aren't necessary.

At the end of the [tree update](#updating-the-tree-accessibilitytreeupdate_tree), after any `AccessibilityNodes` which no longer correspond to DOM nodes have been [dropped](#dropping-nodes-from-the-accessibilitytree-treechange), the [`AccessibilityUpdate`](#accessibilityupdate) converts the `ActionRequest`s into [`AccessibilityActionRequest`](https://doc.servo.org/layout_api/struct.AccessibilityActionRequest.html)s, by looking up the `OpaqueNode` for the `AccessibilityNode` with the ID matching the `ActionRequest`'s [`target_node`](https://doc.servo.org/accesskit/struct.ActionRequest.html#structfield.target_node) value.

These `AccessibilityActionRequest`s are then passed back to the [`Window`](https://doc.servo.org/script/dom/window/window/struct.Window.html) via the [`ReflowResult`](https://doc.servo.org/layout_api/struct.ReflowResult.html#structfield.pending_accessibility_actions) returned from reflow.
Finally, the `Window` can convert the `OpaqueNode`s back into DOM [`Node`](https://doc.servo.org/script/dom/node/node/struct.Node.html)s, and perform the appropriate action.
For example, for a [`Click`](https://docs.rs/accesskit/latest/accesskit/enum.Action.html#variant.Click) action, we [fire a synthetic click](https://doc.servo.org/script/dom/node/node/struct.Node.html#method.fire_synthetic_pointer_event_not_trusted).

### Ensuring `AccessibilityNode`s don't outlive their corresponding DOM nodes

One of the challenges introduced by keeping the accessibility tree in [`layout`](https://doc.servo.org/layout/), rather than [`script`](https://doc.servo.org/script/), is that the accessibility tree can't use the [smart pointers](https://doc.servo.org/script/dom/index.html#memory-management) used in `script` to keep live references to DOM nodes.

The accessibility tree uses [`OpaqueNode`](https://doc.servo.org/style_traits/dom/struct.OpaqueNode.html)s as lookup keys to retrieve the `AccessibilityNode` corresponding to a given DOM node, and in some cases to send back to `script` to convert back into a DOM [`Node`](https://doc.servo.org/script/dom/node/node/struct.Node.html).
If a DOM node were garbage collected before its corresponding `AccessibilityNode` was [removed](#dropping-nodes-from-the-accessibilitytree-treechange), it's theoretically possible that a new DOM node could end up with the same `OpaqueNode` value, meaning the accessibility tree would retrieve the `AccessibilityNode` corresponding to the old DOM node rather than correctly creating a new `AccessibilityNode` for the new DOM node.
And since using `OpaqueNode`s to retrieve DOM nodes (via [`Node::from_untrusted_node_address()`](https://doc.servo.org/script/dom/node/node/struct.Node.html#method.from_untrusted_node_address)) is very risky, we need to make sure any `OpaqueNode` we retain in the accessibility tree at the end of an accessibility update corresponds to a live DOM node.

We ensure DOM nodes aren't garbage collected before their corresponding `AccessibilityNode`s are [dropped](#dropping-nodes-from-the-accessibilitytree-treechange) from the accessibility tree by [rooting](https://doc.servo.org/script/dom/bindings/root/struct.Root.html) any DOM node which is removed from the tree until the next time the accessibility tree is updated.
These nodes are retained in [`AccessibilityData::rooted_nodes`](https://doc.servo.org/script/dom/document/accessibility_data/struct.AccessibilityData.html#structfield.rooted_nodes), which is drained during [reflow](https://doc.servo.org/script/dom/window/window/struct.Window.html#method.reflow), while DOM mutations are prevented.
