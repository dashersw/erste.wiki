 src/components/sidebar/sidebar.js src/components/tab-view/tab-view.js --partial params-table.hbs
## Classes

<dl>
<dt><a href="#Component">Component</a> ⇐ <code>EventEmitter</code></dt>
<dd><p><a href="#Component">Component</a> is a role that determines an aspect of your user interface.
It defines what your users see on the page. Every <a href="#Component">Component</a> includes
a set of behaviors, like what happens when a user clicks on a button.</p>
<p><a href="#Component">Component</a>s should be dummy, in that they should have no memory,
or state, of their own. <a href="#Component">Component</a>s know how to draw a user interface
and how to handle user input; whose business logic should be delegated to
other classes in the system.</p>
</dd>
<dt><a href="#View">View</a> ⇐ <code><a href="#Component">Component</a></code></dt>
<dd><p>The default view class for all the views in an erste application. A
<a href="#View">View</a> is simply a <a href="#Component">Component</a> with additional
convenience features. For example, a <a href="#View">View</a> renders to <code>document.body</code>
by default, whereas a <a href="#Component">Component</a> silently ignores the call if no root
is provided. Also, regardless of the template, a <code>view</code> attribute is added
to the root DOM elements of each <a href="#View">View</a>, so that uniform styling
across all views is possible without much heavy-lifting.</p>
<p>For implementing full-screen, navigable views, users should subclass
<a href="#View">View</a>.</p>
<p>erste requires you to manually instantiate
all the views in your application.</p>
</dd>
<dt><a href="#ViewManager">ViewManager</a></dt>
<dd><p>This class handles view transitions and view history in a consistent
manner similar to <code>NavigationController</code>s in other frameworks.
An instance of this class should be used by views that will contain other
views, and will allow navigation in between them.</p>
<p>Also, each multi-view application should have at least one root
<a href="#ViewManager">ViewManager</a>.</p>
</dd>
<dt><a href="#InfiniteScroll">InfiniteScroll</a> ⇐ <code><a href="#Component">Component</a></code></dt>
<dd></dd>
<dt><a href="#NavBar">NavBar</a> ⇐ <code><a href="#Component">Component</a></code></dt>
<dd></dd>
<dt><a href="#PullToRefresh">PullToRefresh</a> ⇐ <code><a href="#Component">Component</a></code></dt>
<dd></dd>
<dt><a href="#Sidebar">Sidebar</a> ⇐ <code><a href="#Component">Component</a></code></dt>
<dd></dd>
<dt><a href="#TabView">TabView</a> ⇐ <code><a href="#View">View</a></code></dt>
<dd></dd>
</dl>

<a name="Component"></a>

## Component ⇐ <code>EventEmitter</code>
[Component](#Component) is a role that determines an aspect of your user interface.
It defines what your users see on the page. Every [Component](#Component) includes
a set of behaviors, like what happens when a user clicks on a button.

[Component](#Component)s should be dummy, in that they should have no memory,
or state, of their own. [Component](#Component)s know how to draw a user interface
and how to handle user input; whose business logic should be delegated to
other classes in the system.

**Kind**: global class
**Extends**: <code>EventEmitter</code>

* [Component](#Component) ⇐ <code>EventEmitter</code>
    * [new Component()](#new_Component_new)
    * [.id](#Component+id) ⇒ <code>string</code>
    * [.el](#Component+el) ⇒ <code>HTMLElement</code>
    * [.tagExtension_()](#Component+tagExtension_)
    * [.toString()](#Component+toString)
    * [.$$(selector)](#Component+$$) ⇒ <code>Array.&lt;!Element&gt;</code>
    * [.$(selector)](#Component+$) ⇒ <code>Element</code>
    * [.render(rootEl, [opt_index])](#Component+render) ⇒ <code>boolean</code>
    * [.onAfterRender()](#Component+onAfterRender)
    * [.template()](#Component+template) ⇒ <code>string</code>
    * [.dispose()](#Component+dispose)

<a name="new_Component_new"></a>

### new Component()
Creates a new [View](#View) instance. Users should subclass this class
to incorporate their own functionality, as the default View instance
doesn't provide anything out of the box.

**Example**
```js
import {Component} from 'erste';

class ButtonWithLabel extends Component {
    template() {
        return `
        <button-with-label>
            <h1>Hello world!</h1>
            <button>Tap me!</button>
        </button-with-label>
        `;
    }

    onTapButton() {
        this.$('h1').innerText = 'Thanks for the tap!';
    }

    get events() {
        return {
            'tap': {
                'button': this.onTapButton
            }
        }
    }
}
```
<a name="Component+id"></a>

### component.id ⇒ <code>string</code>
The auto-generated, unique id of the [Component](#Component).

**Kind**: instance property of <code>[Component](#Component)</code>
<a name="Component+el"></a>

### component.el ⇒ <code>HTMLElement</code>
The DOM element of the [Component](#Component). This is a getter that first
checks whether the component has been rendered as a DOM element, and
returns the `HTMLElement` if so. If the component hasn't been rendered
yet, it looks for the element in the DOM. If it's still not yet in the
DOM, it renders the element to a DOM element and returns it accordingly.

**Kind**: instance property of <code>[Component](#Component)</code>
<a name="Component+tagExtension_"></a>

### component.tagExtension_()
Provides template for populating the `id` field of a component.

Should not be overridden.

**Kind**: instance method of <code>[Component](#Component)</code>
**Access**: protected
<a name="Component+toString"></a>

### component.toString()
This method makes sure that users can conveniently include
[Component](#Component)s in the template of an owner component. Whenever a
[Component](#Component) is cast to a string, we calculate the template and
return it.

Notice that this is only a template, and does not correspond to the
actual [Component](#Component) instance. In other words, one can't move a
[Component](#Component) instance from a parent to a new parent simply by using
its template in the new parent.

**Kind**: instance method of <code>[Component](#Component)</code>
<a name="Component+$$"></a>

### component.$$(selector) ⇒ <code>Array.&lt;!Element&gt;</code>
Given a query selector, returns an array of child `Element`s of this
[Component](#Component) or an empty array if no results are found. This is a
wrapper around `el.querySelectorAll`, and conveniently returns an array
instead of a `NodeList`, so all array operations work.

**Kind**: instance method of <code>[Component](#Component)</code>
**Returns**: <code>Array.&lt;!Element&gt;</code> - The list of child `Element`s or an empty list

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector to retrieve child `Element`s |

<a name="Component+$"></a>

### component.$(selector) ⇒ <code>Element</code>
Given a query selector, returns the first child `Element` of this
[Component](#Component) or null if no results are found or the
[Component](#Component) hasn't been rendered yet. This is a wrapper around
`el.querySelector`.

**Kind**: instance method of <code>[Component](#Component)</code>

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector |

<a name="Component+render"></a>

### component.render(rootEl, [opt_index]) ⇒ <code>boolean</code>
Renders the [Component](#Component) into a given parent DOM element and returns
the result. May be called with an optional index to indicate where the
DOM element of this [Component](#Component) should be inserted in the parent.

**Kind**: instance method of <code>[Component](#Component)</code>
**Returns**: <code>boolean</code> - Whether the component is rendered. Note that it might
have already been rendered, not as a direct result of this call to
[component.render()](#Component+render).

| Param | Type | Description |
| --- | --- | --- |
| rootEl | <code>Element</code> | Root element to render this component in. |
| [opt_index] | <code>number</code> | The index of this component within the parent component. This may be used to render a new child before an existing child in the parent. |

<a name="Component+onAfterRender"></a>

### component.onAfterRender()
This method is called after a render process either as a direct result
of a [component.render()](#Component+render) call or after the
template of this component is inserted into the DOM.

Subclasses should override this method for tasks that should be done
when the [Component](#Component) is in the document.

**Kind**: instance method of <code>[Component](#Component)</code>
<a name="Component+template"></a>

### component.template() ⇒ <code>string</code>
Default template for [Component](#Component)s. Returns an empty `<div>` by
default and should be overridden to provide actual HTML templates.

A template can also contain another [Component](#Component) directly, as in the
example below. This is a very handy way of rendering component
hierarchies.

**Kind**: instance method of <code>[Component](#Component)</code>
**Example**
```js
template() {
    this.buttonWithLabel = new ButtonWithLabel();

    return `
    <div>
        <h1>Label</h1>
        ${this.buttonWithLabel}
    </div>
    `;
}
```
<a name="Component+dispose"></a>

### component.dispose()
This method should be called when this [Component](#Component) is being
removed.

Make sure to override this method in your [Component](#Component)s if
they have side effects that should be cleared, e.g. removing event
listeners, and make sure to call `super()`.

The base implementation here removes all event listeners attached to this
[Component](#Component) and also removes the [Component](#Component) from the
[ComponentManager](ComponentManager). Finally, it removes the DOM element from the
document.

**Kind**: instance method of <code>[Component](#Component)</code>
<a name="View"></a>

## View ⇐ <code>[Component](#Component)</code>
The default view class for all the views in an erste application. A
[View](#View) is simply a [Component](#Component) with additional
convenience features. For example, a [View](#View) renders to `document.body`
by default, whereas a [Component](#Component) silently ignores the call if no root
is provided. Also, regardless of the template, a `view` attribute is added
to the root DOM elements of each [View](#View), so that uniform styling
across all views is possible without much heavy-lifting.

For implementing full-screen, navigable views, users should subclass
[View](#View).

erste requires you to manually instantiate
all the views in your application.

**Kind**: global class
**Extends**: <code>[Component](#Component)</code>

* [View](#View) ⇐ <code>[Component](#Component)</code>
    * [new View()](#new_View_new)
    * _instance_
        * [.index](#View+index) : <code>number</code>
        * [.supportsBackGesture](#View+supportsBackGesture) : <code>boolean</code>
        * [.hasSidebar](#View+hasSidebar) : <code>boolean</code>
        * [.id](#Component+id) ⇒ <code>string</code>
        * [.el](#Component+el) ⇒ <code>HTMLElement</code>
        * [.onActivation()](#View+onActivation)
        * [.tagExtension_()](#Component+tagExtension_)
        * [.toString()](#Component+toString)
        * [.$$(selector)](#Component+$$) ⇒ <code>Array.&lt;!Element&gt;</code>
        * [.$(selector)](#Component+$) ⇒ <code>Element</code>
        * [.render(rootEl, [opt_index])](#Component+render) ⇒ <code>boolean</code>
        * [.onAfterRender()](#Component+onAfterRender)
        * [.template()](#Component+template) ⇒ <code>string</code>
        * [.dispose()](#Component+dispose)
    * _static_
        * [.WIDTH](#View.WIDTH) ⇒ <code>number</code>

<a name="new_View_new"></a>

### new View()
Creates a new [View](#View) instance. Users should subclass this class
to incorporate their own functionality, as the default View instance
doesn't provide anything out of the box.

**Example**
```js
class RootView extends erste.View {
    template() {
        return `
        <root-view>
            <h1>Hello world!</h1>
            <button>Click me!</button>
        </root-view>
        `;
    }

    onTapButton() {
        this.$('h1').innerText = 'Thanks for the tap!';
    }

    get events() {
        return {
            'tap': {
                'button': this.onTapButton
            }
        }
    }
}

new RootView().render(); // renders into body.
```
<a name="View+index"></a>

### view.index : <code>number</code>
View index in z-axis. This is used as the Z-value for initial translate3d
CSS declaration.

**Kind**: instance property of <code>[View](#View)</code>
<a name="View+supportsBackGesture"></a>

### view.supportsBackGesture : <code>boolean</code>
Determines whether the view should support back gestures to
go back in history of a [ViewManager](#ViewManager).

**Kind**: instance property of <code>[View](#View)</code>
<a name="View+hasSidebar"></a>

### view.hasSidebar : <code>boolean</code>
Determines whether the view allows swipe / drag gestures to reveal an
associated sidebar. This lets the view manager orchestrate the touch gestures
for revealing the sidebar menu.

**Kind**: instance property of <code>[View](#View)</code>
<a name="Component+id"></a>

### view.id ⇒ <code>string</code>
The auto-generated, unique id of the [Component](#Component).

**Kind**: instance property of <code>[View](#View)</code>
<a name="Component+el"></a>

### view.el ⇒ <code>HTMLElement</code>
The DOM element of the [Component](#Component). This is a getter that first
checks whether the component has been rendered as a DOM element, and
returns the `HTMLElement` if so. If the component hasn't been rendered
yet, it looks for the element in the DOM. If it's still not yet in the
DOM, it renders the element to a DOM element and returns it accordingly.

**Kind**: instance property of <code>[View](#View)</code>
<a name="View+onActivation"></a>

### view.onActivation()
This method is called after the view is activated by a ViewManager, i.e.,
either `pull`ed or set as the current view using
[setCurrentView](#ViewManager+setCurrentView).

Subclasses should override this method for tasks that should be done
when the View is in viewport, such as updating information, etc.

**Kind**: instance method of <code>[View](#View)</code>
<a name="Component+tagExtension_"></a>

### view.tagExtension_()
Provides template for populating the `id` field of a component.

Should not be overridden.

**Kind**: instance method of <code>[View](#View)</code>
**Overrides**: <code>[tagExtension_](#Component+tagExtension_)</code>
**Access**: protected
<a name="Component+toString"></a>

### view.toString()
This method makes sure that users can conveniently include
[Component](#Component)s in the template of an owner component. Whenever a
[Component](#Component) is cast to a string, we calculate the template and
return it.

Notice that this is only a template, and does not correspond to the
actual [Component](#Component) instance. In other words, one can't move a
[Component](#Component) instance from a parent to a new parent simply by using
its template in the new parent.

**Kind**: instance method of <code>[View](#View)</code>
<a name="Component+$$"></a>

### view.$$(selector) ⇒ <code>Array.&lt;!Element&gt;</code>
Given a query selector, returns an array of child `Element`s of this
[Component](#Component) or an empty array if no results are found. This is a
wrapper around `el.querySelectorAll`, and conveniently returns an array
instead of a `NodeList`, so all array operations work.

**Kind**: instance method of <code>[View](#View)</code>
**Returns**: <code>Array.&lt;!Element&gt;</code> - The list of child `Element`s or an empty list

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector to retrieve child `Element`s |

<a name="Component+$"></a>

### view.$(selector) ⇒ <code>Element</code>
Given a query selector, returns the first child `Element` of this
[Component](#Component) or null if no results are found or the
[Component](#Component) hasn't been rendered yet. This is a wrapper around
`el.querySelector`.

**Kind**: instance method of <code>[View](#View)</code>

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector |

<a name="Component+render"></a>

### view.render(rootEl, [opt_index]) ⇒ <code>boolean</code>
Renders the [Component](#Component) into a given parent DOM element and returns
the result. May be called with an optional index to indicate where the
DOM element of this [Component](#Component) should be inserted in the parent.

**Kind**: instance method of <code>[View](#View)</code>
**Overrides**: <code>[render](#Component+render)</code>
**Returns**: <code>boolean</code> - Whether the component is rendered. Note that it might
have already been rendered, not as a direct result of this call to
[component.render()](#Component+render).

| Param | Type | Description |
| --- | --- | --- |
| rootEl | <code>Element</code> | Root element to render this component in. |
| [opt_index] | <code>number</code> | The index of this component within the parent component. This may be used to render a new child before an existing child in the parent. |

<a name="Component+onAfterRender"></a>

### view.onAfterRender()
This method is called after a render process either as a direct result
of a [component.render()](#Component+render) call or after the
template of this component is inserted into the DOM.

Subclasses should override this method for tasks that should be done
when the [Component](#Component) is in the document.

**Kind**: instance method of <code>[View](#View)</code>
**Overrides**: <code>[onAfterRender](#Component+onAfterRender)</code>
<a name="Component+template"></a>

### view.template() ⇒ <code>string</code>
Default template for [Component](#Component)s. Returns an empty `<div>` by
default and should be overridden to provide actual HTML templates.

A template can also contain another [Component](#Component) directly, as in the
example below. This is a very handy way of rendering component
hierarchies.

**Kind**: instance method of <code>[View](#View)</code>
**Overrides**: <code>[template](#Component+template)</code>
**Example**
```js
template() {
    this.buttonWithLabel = new ButtonWithLabel();

    return `
    <div>
        <h1>Label</h1>
        ${this.buttonWithLabel}
    </div>
    `;
}
```
<a name="Component+dispose"></a>

### view.dispose()
This method should be called when this [Component](#Component) is being
removed.

Make sure to override this method in your [Component](#Component)s if
they have side effects that should be cleared, e.g. removing event
listeners, and make sure to call `super()`.

The base implementation here removes all event listeners attached to this
[Component](#Component) and also removes the [Component](#Component) from the
[ComponentManager](ComponentManager). Finally, it removes the DOM element from the
document.

**Kind**: instance method of <code>[View](#View)</code>
<a name="View.WIDTH"></a>

### View.WIDTH ⇒ <code>number</code>
Returns the width of the viewport in pixels.

**Kind**: static property of <code>[View](#View)</code>
**Returns**: <code>number</code> - The device width.
<a name="ViewManager"></a>

## ViewManager
This class handles view transitions and view history in a consistent
manner similar to `NavigationController`s in other frameworks.
An instance of this class should be used by views that will contain other
views, and will allow navigation in between them.

Also, each multi-view application should have at least one root
[ViewManager](#ViewManager).

**Kind**: global class

* [ViewManager](#ViewManager)
    * [new ViewManager([opt_root])](#new_ViewManager_new)
    * _instance_
        * [.history](#ViewManager+history) : <code>Array.&lt;!View&gt;</code>
        * [.currentView](#ViewManager+currentView) : <code>[View](#View)</code>
        * [.getLastViewInHistory()](#ViewManager+getLastViewInHistory) ⇒ <code>[View](#View)</code>
        * [.pull(view, [opt_canGoBack])](#ViewManager+pull)
        * [.canGoBack()](#ViewManager+canGoBack) ⇒ <code>boolean</code>
        * [.push()](#ViewManager+push)
        * [.setCurrentView(view, [opt_noDispose])](#ViewManager+setCurrentView)
        * [.toggleSidebar()](#ViewManager+toggleSidebar)
    * _static_
        * [.State](#ViewManager.State) : <code>enum</code>

<a name="new_ViewManager_new"></a>

### new ViewManager([opt_root])
[ViewManager](#ViewManager) constructor. At least one [ViewManager](#ViewManager) should
be present in all multi-view erste applications.


| Param | Type | Description |
| --- | --- | --- |
| [opt_root] | <code>Element</code> &#124; <code>[View](#View)</code> | Root element for this [ViewManager](#ViewManager). Default is `document.body`. Can also be a [View](#View), in which case the root element will be the [el](#Component+el) of the aforementioned View. In this case, the View instance should be rendered before any view interactions are done via [viewManager.pull](#ViewManager+pull) or other [ViewManager](#ViewManager) methods. |

<a name="ViewManager+history"></a>

### viewManager.history : <code>Array.&lt;!View&gt;</code>
Array of views stored in memory. When
[viewManager.pull](#ViewManager+pull) is called with the second
argument set to `true`, meaning the user should be able to go back,
the current view is pushed to this array.

When it's time to reset the history, all views in history are
disposed.

**Kind**: instance property of <code>[ViewManager](#ViewManager)</code>
<a name="ViewManager+currentView"></a>

### viewManager.currentView : <code>[View](#View)</code>
Current active view.

**Kind**: instance property of <code>[ViewManager](#ViewManager)</code>
<a name="ViewManager+getLastViewInHistory"></a>

### viewManager.getLastViewInHistory() ⇒ <code>[View](#View)</code>
Returns the last view in this [ViewManager](#ViewManager)'s
[history](#ViewManager+history), and null if the
[history](#ViewManager+history) is empty.

This may be used to send messages to whatever the previous [View](#View)
is in the history right before a
[viewManager.push()](#ViewManager+pull) call.

**Kind**: instance method of <code>[ViewManager](#ViewManager)</code>
<a name="ViewManager+pull"></a>

### viewManager.pull(view, [opt_canGoBack])
**Kind**: instance method of <code>[ViewManager](#ViewManager)</code>

| Param | Type | Description |
| --- | --- | --- |
| view | <code>[View](#View)</code> | [View](#View) instance to pull into the scene. |
| [opt_canGoBack] | <code>boolean</code> | Whether the [ViewManager](#ViewManager) should keep history so that one can go back to the previous [View](#View). Has a hard-coded transition effect similar to iOS7+. |

<a name="ViewManager+canGoBack"></a>

### viewManager.canGoBack() ⇒ <code>boolean</code>
Returns true if there is one or more views in history,
returns false otherwise.

**Kind**: instance method of <code>[ViewManager](#ViewManager)</code>
**Returns**: <code>boolean</code> - Whether the view manager can push current view.
<a name="ViewManager+push"></a>

### viewManager.push()
Switches to the previous view if there's one, and ignores the call if
the [history](#ViewManager+history) is empty.

Has a hard-coded transition effect similar to iOS7+.

**Kind**: instance method of <code>[ViewManager](#ViewManager)</code>
<a name="ViewManager+setCurrentView"></a>

### viewManager.setCurrentView(view, [opt_noDispose])
Makes a given view the foremost view without animations and with
disposing previous views in history.

**Kind**: instance method of <code>[ViewManager](#ViewManager)</code>
**Noalias**:

| Param | Type | Description |
| --- | --- | --- |
| view | <code>[View](#View)</code> | The view to set as the foremost view. |
| [opt_noDispose] | <code>boolean</code> | Whether to dispose the current view. |

<a name="ViewManager+toggleSidebar"></a>

### viewManager.toggleSidebar()
Toggles the sidebar on or off according to its current state.
This is to be used for a menu button, for example.

**Kind**: instance method of <code>[ViewManager](#ViewManager)</code>
<a name="ViewManager.State"></a>

### ViewManager.State : <code>enum</code>
View manager states.

**Kind**: static enum of <code>[ViewManager](#ViewManager)</code>
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| DEFAULT | <code>string</code> | <code>&quot;default&quot;</code> |
| STARTED_GESTURE | <code>string</code> | <code>&quot;started&quot;</code> |
| CLOSING_SIDEBAR | <code>string</code> | <code>&quot;closingSidebar&quot;</code> |
| OPENING_SIDEBAR | <code>string</code> | <code>&quot;openingSidebar&quot;</code> |
| SIDEBAR_OPEN | <code>string</code> | <code>&quot;sidebarOpen&quot;</code> |
| GOING_TO_BACK_VIEW | <code>string</code> | <code>&quot;going&quot;</code> |

<a name="InfiniteScroll"></a>

## InfiniteScroll ⇐ <code>[Component](#Component)</code>
**Kind**: global class
**Extends**: <code>[Component](#Component)</code>

* [InfiniteScroll](#InfiniteScroll) ⇐ <code>[Component](#Component)</code>
    * [new InfiniteScroll([opt_el])](#new_InfiniteScroll_new)
    * [.endOfListText](#InfiniteScroll+endOfListText) : <code>string</code>
    * [.id](#Component+id) ⇒ <code>string</code>
    * [.el](#Component+el) ⇒ <code>HTMLElement</code>
    * [.reset()](#InfiniteScroll+reset)
    * [.register(el)](#InfiniteScroll+register)
    * [.showSpinner()](#InfiniteScroll+showSpinner)
    * [.showEndOfList()](#InfiniteScroll+showEndOfList)
    * [.tagExtension_()](#Component+tagExtension_)
    * [.toString()](#Component+toString)
    * [.$$(selector)](#Component+$$) ⇒ <code>Array.&lt;!Element&gt;</code>
    * [.$(selector)](#Component+$) ⇒ <code>Element</code>
    * [.render(rootEl, [opt_index])](#Component+render) ⇒ <code>boolean</code>
    * [.onAfterRender()](#Component+onAfterRender)
    * [.template()](#Component+template) ⇒ <code>string</code>
    * [.dispose()](#Component+dispose)

<a name="new_InfiniteScroll_new"></a>

### new InfiniteScroll([opt_el])
InfiniteScrollComponent is a small component which checks the scroll
position of a given DOM element, and if it's in
an appropriate position, fires a LOAD event for the parent component
to act upon. When the parent component is
done loading new items, it should reset this InfiniteScrollComponent
with the reset() method.


| Param | Type | Description |
| --- | --- | --- |
| [opt_el] | <code>Element</code> | Optional element to track its scroll. |

<a name="InfiniteScroll+endOfListText"></a>

### infiniteScroll.endOfListText : <code>string</code>
Message to show when no more items are available to load.

**Kind**: instance property of <code>[InfiniteScroll](#InfiniteScroll)</code>
<a name="Component+id"></a>

### infiniteScroll.id ⇒ <code>string</code>
The auto-generated, unique id of the [Component](#Component).

**Kind**: instance property of <code>[InfiniteScroll](#InfiniteScroll)</code>
<a name="Component+el"></a>

### infiniteScroll.el ⇒ <code>HTMLElement</code>
The DOM element of the [Component](#Component). This is a getter that first
checks whether the component has been rendered as a DOM element, and
returns the `HTMLElement` if so. If the component hasn't been rendered
yet, it looks for the element in the DOM. If it's still not yet in the
DOM, it renders the element to a DOM element and returns it accordingly.

**Kind**: instance property of <code>[InfiniteScroll](#InfiniteScroll)</code>
<a name="InfiniteScroll+reset"></a>

### infiniteScroll.reset()
Resets the component state to default. This should be used to signal
the end of loading so that this component
can again check for loading.

**Kind**: instance method of <code>[InfiniteScroll](#InfiniteScroll)</code>
<a name="InfiniteScroll+register"></a>

### infiniteScroll.register(el)
Registers an element to track its scroll. This can be used for lazily introducing an element to track.

**Kind**: instance method of <code>[InfiniteScroll](#InfiniteScroll)</code>

| Param | Type | Description |
| --- | --- | --- |
| el | <code>Element</code> | Element to track. |

<a name="InfiniteScroll+showSpinner"></a>

### infiniteScroll.showSpinner()
Shows spinner during load.

**Kind**: instance method of <code>[InfiniteScroll](#InfiniteScroll)</code>
<a name="InfiniteScroll+showEndOfList"></a>

### infiniteScroll.showEndOfList()
Shows end of list message if no more items are available.

**Kind**: instance method of <code>[InfiniteScroll](#InfiniteScroll)</code>
<a name="Component+tagExtension_"></a>

### infiniteScroll.tagExtension_()
Provides template for populating the `id` field of a component.

Should not be overridden.

**Kind**: instance method of <code>[InfiniteScroll](#InfiniteScroll)</code>
**Access**: protected
<a name="Component+toString"></a>

### infiniteScroll.toString()
This method makes sure that users can conveniently include
[Component](#Component)s in the template of an owner component. Whenever a
[Component](#Component) is cast to a string, we calculate the template and
return it.

Notice that this is only a template, and does not correspond to the
actual [Component](#Component) instance. In other words, one can't move a
[Component](#Component) instance from a parent to a new parent simply by using
its template in the new parent.

**Kind**: instance method of <code>[InfiniteScroll](#InfiniteScroll)</code>
<a name="Component+$$"></a>

### infiniteScroll.$$(selector) ⇒ <code>Array.&lt;!Element&gt;</code>
Given a query selector, returns an array of child `Element`s of this
[Component](#Component) or an empty array if no results are found. This is a
wrapper around `el.querySelectorAll`, and conveniently returns an array
instead of a `NodeList`, so all array operations work.

**Kind**: instance method of <code>[InfiniteScroll](#InfiniteScroll)</code>
**Returns**: <code>Array.&lt;!Element&gt;</code> - The list of child `Element`s or an empty list

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector to retrieve child `Element`s |

<a name="Component+$"></a>

### infiniteScroll.$(selector) ⇒ <code>Element</code>
Given a query selector, returns the first child `Element` of this
[Component](#Component) or null if no results are found or the
[Component](#Component) hasn't been rendered yet. This is a wrapper around
`el.querySelector`.

**Kind**: instance method of <code>[InfiniteScroll](#InfiniteScroll)</code>

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector |

<a name="Component+render"></a>

### infiniteScroll.render(rootEl, [opt_index]) ⇒ <code>boolean</code>
Renders the [Component](#Component) into a given parent DOM element and returns
the result. May be called with an optional index to indicate where the
DOM element of this [Component](#Component) should be inserted in the parent.

**Kind**: instance method of <code>[InfiniteScroll](#InfiniteScroll)</code>
**Overrides**: <code>[render](#Component+render)</code>
**Returns**: <code>boolean</code> - Whether the component is rendered. Note that it might
have already been rendered, not as a direct result of this call to
[component.render()](#Component+render).

| Param | Type | Description |
| --- | --- | --- |
| rootEl | <code>Element</code> | Root element to render this component in. |
| [opt_index] | <code>number</code> | The index of this component within the parent component. This may be used to render a new child before an existing child in the parent. |

<a name="Component+onAfterRender"></a>

### infiniteScroll.onAfterRender()
This method is called after a render process either as a direct result
of a [component.render()](#Component+render) call or after the
template of this component is inserted into the DOM.

Subclasses should override this method for tasks that should be done
when the [Component](#Component) is in the document.

**Kind**: instance method of <code>[InfiniteScroll](#InfiniteScroll)</code>
<a name="Component+template"></a>

### infiniteScroll.template() ⇒ <code>string</code>
Default template for [Component](#Component)s. Returns an empty `<div>` by
default and should be overridden to provide actual HTML templates.

A template can also contain another [Component](#Component) directly, as in the
example below. This is a very handy way of rendering component
hierarchies.

**Kind**: instance method of <code>[InfiniteScroll](#InfiniteScroll)</code>
**Overrides**: <code>[template](#Component+template)</code>
**Example**
```js
template() {
    this.buttonWithLabel = new ButtonWithLabel();

    return `
    <div>
        <h1>Label</h1>
        ${this.buttonWithLabel}
    </div>
    `;
}
```
<a name="Component+dispose"></a>

### infiniteScroll.dispose()
This method should be called when this [Component](#Component) is being
removed.

Make sure to override this method in your [Component](#Component)s if
they have side effects that should be cleared, e.g. removing event
listeners, and make sure to call `super()`.

The base implementation here removes all event listeners attached to this
[Component](#Component) and also removes the [Component](#Component) from the
[ComponentManager](ComponentManager). Finally, it removes the DOM element from the
document.

**Kind**: instance method of <code>[InfiniteScroll](#InfiniteScroll)</code>
**Overrides**: <code>[dispose](#Component+dispose)</code>
<a name="NavBar"></a>

## NavBar ⇐ <code>[Component](#Component)</code>
**Kind**: global class
**Extends**: <code>[Component](#Component)</code>

* [NavBar](#NavBar) ⇐ <code>[Component](#Component)</code>
    * [new NavBar([opt_config])](#new_NavBar_new)
    * _instance_
        * [.id](#Component+id) ⇒ <code>string</code>
        * [.el](#Component+el) ⇒ <code>HTMLElement</code>
        * [.onBackButtonTap()](#NavBar+onBackButtonTap)
        * [.tagExtension_()](#Component+tagExtension_)
        * [.toString()](#Component+toString)
        * [.$$(selector)](#Component+$$) ⇒ <code>Array.&lt;!Element&gt;</code>
        * [.$(selector)](#Component+$) ⇒ <code>Element</code>
        * [.render(rootEl, [opt_index])](#Component+render) ⇒ <code>boolean</code>
        * [.onAfterRender()](#Component+onAfterRender)
        * [.template()](#Component+template) ⇒ <code>string</code>
        * [.dispose()](#Component+dispose)
    * _static_
        * [.NavBarOptions](#NavBar.NavBarOptions) : <code>Object</code>

<a name="new_NavBar_new"></a>

### new NavBar([opt_config])
Includes back button for back navigation.


| Param | Type | Description |
| --- | --- | --- |
| [opt_config] | <code>[NavBarOptions](#NavBar.NavBarOptions)</code> | Config parameters to        include things like title. |

<a name="Component+id"></a>

### navBar.id ⇒ <code>string</code>
The auto-generated, unique id of the [Component](#Component).

**Kind**: instance property of <code>[NavBar](#NavBar)</code>
<a name="Component+el"></a>

### navBar.el ⇒ <code>HTMLElement</code>
The DOM element of the [Component](#Component). This is a getter that first
checks whether the component has been rendered as a DOM element, and
returns the `HTMLElement` if so. If the component hasn't been rendered
yet, it looks for the element in the DOM. If it's still not yet in the
DOM, it renders the element to a DOM element and returns it accordingly.

**Kind**: instance property of <code>[NavBar](#NavBar)</code>
<a name="NavBar+onBackButtonTap"></a>

### navBar.onBackButtonTap()
Back button tap event handler.

**Kind**: instance method of <code>[NavBar](#NavBar)</code>
<a name="Component+tagExtension_"></a>

### navBar.tagExtension_()
Provides template for populating the `id` field of a component.

Should not be overridden.

**Kind**: instance method of <code>[NavBar](#NavBar)</code>
**Access**: protected
<a name="Component+toString"></a>

### navBar.toString()
This method makes sure that users can conveniently include
[Component](#Component)s in the template of an owner component. Whenever a
[Component](#Component) is cast to a string, we calculate the template and
return it.

Notice that this is only a template, and does not correspond to the
actual [Component](#Component) instance. In other words, one can't move a
[Component](#Component) instance from a parent to a new parent simply by using
its template in the new parent.

**Kind**: instance method of <code>[NavBar](#NavBar)</code>
<a name="Component+$$"></a>

### navBar.$$(selector) ⇒ <code>Array.&lt;!Element&gt;</code>
Given a query selector, returns an array of child `Element`s of this
[Component](#Component) or an empty array if no results are found. This is a
wrapper around `el.querySelectorAll`, and conveniently returns an array
instead of a `NodeList`, so all array operations work.

**Kind**: instance method of <code>[NavBar](#NavBar)</code>
**Returns**: <code>Array.&lt;!Element&gt;</code> - The list of child `Element`s or an empty list

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector to retrieve child `Element`s |

<a name="Component+$"></a>

### navBar.$(selector) ⇒ <code>Element</code>
Given a query selector, returns the first child `Element` of this
[Component](#Component) or null if no results are found or the
[Component](#Component) hasn't been rendered yet. This is a wrapper around
`el.querySelector`.

**Kind**: instance method of <code>[NavBar](#NavBar)</code>

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector |

<a name="Component+render"></a>

### navBar.render(rootEl, [opt_index]) ⇒ <code>boolean</code>
Renders the [Component](#Component) into a given parent DOM element and returns
the result. May be called with an optional index to indicate where the
DOM element of this [Component](#Component) should be inserted in the parent.

**Kind**: instance method of <code>[NavBar](#NavBar)</code>
**Returns**: <code>boolean</code> - Whether the component is rendered. Note that it might
have already been rendered, not as a direct result of this call to
[component.render()](#Component+render).

| Param | Type | Description |
| --- | --- | --- |
| rootEl | <code>Element</code> | Root element to render this component in. |
| [opt_index] | <code>number</code> | The index of this component within the parent component. This may be used to render a new child before an existing child in the parent. |

<a name="Component+onAfterRender"></a>

### navBar.onAfterRender()
This method is called after a render process either as a direct result
of a [component.render()](#Component+render) call or after the
template of this component is inserted into the DOM.

Subclasses should override this method for tasks that should be done
when the [Component](#Component) is in the document.

**Kind**: instance method of <code>[NavBar](#NavBar)</code>
<a name="Component+template"></a>

### navBar.template() ⇒ <code>string</code>
Default template for [Component](#Component)s. Returns an empty `<div>` by
default and should be overridden to provide actual HTML templates.

A template can also contain another [Component](#Component) directly, as in the
example below. This is a very handy way of rendering component
hierarchies.

**Kind**: instance method of <code>[NavBar](#NavBar)</code>
**Overrides**: <code>[template](#Component+template)</code>
**Example**
```js
template() {
    this.buttonWithLabel = new ButtonWithLabel();

    return `
    <div>
        <h1>Label</h1>
        ${this.buttonWithLabel}
    </div>
    `;
}
```
<a name="Component+dispose"></a>

### navBar.dispose()
This method should be called when this [Component](#Component) is being
removed.

Make sure to override this method in your [Component](#Component)s if
they have side effects that should be cleared, e.g. removing event
listeners, and make sure to call `super()`.

The base implementation here removes all event listeners attached to this
[Component](#Component) and also removes the [Component](#Component) from the
[ComponentManager](ComponentManager). Finally, it removes the DOM element from the
document.

**Kind**: instance method of <code>[NavBar](#NavBar)</code>
<a name="NavBar.NavBarOptions"></a>

### NavBar.NavBarOptions : <code>Object</code>
**Kind**: static typedef of <code>[NavBar](#NavBar)</code>
<a name="PullToRefresh"></a>

## PullToRefresh ⇐ <code>[Component](#Component)</code>
**Kind**: global class
**Extends**: <code>[Component](#Component)</code>

* [PullToRefresh](#PullToRefresh) ⇐ <code>[Component](#Component)</code>
    * [new PullToRefresh([opt_el])](#new_PullToRefresh_new)
    * [.threshold](#PullToRefresh+threshold) : <code>number</code>
    * [.height](#PullToRefresh+height) : <code>number</code>
    * [.arrowOffset](#PullToRefresh+arrowOffset) : <code>number</code>
    * [.id](#Component+id) ⇒ <code>string</code>
    * [.el](#Component+el) ⇒ <code>HTMLElement</code>
    * [.mappings](#PullToRefresh+mappings) : <code>enum</code>
    * [.onShouldRefresh()](#PullToRefresh+onShouldRefresh)
    * [.reset()](#PullToRefresh+reset)
    * [.register(scrollEl, [containerEl])](#PullToRefresh+register)
    * [.checkShouldRefresh()](#PullToRefresh+checkShouldRefresh)
    * [.tagExtension_()](#Component+tagExtension_)
    * [.toString()](#Component+toString)
    * [.$$(selector)](#Component+$$) ⇒ <code>Array.&lt;!Element&gt;</code>
    * [.$(selector)](#Component+$) ⇒ <code>Element</code>
    * [.render(rootEl, [opt_index])](#Component+render) ⇒ <code>boolean</code>
    * [.onAfterRender()](#Component+onAfterRender)
    * [.template()](#Component+template) ⇒ <code>string</code>
    * [.dispose()](#Component+dispose)

<a name="new_PullToRefresh_new"></a>

### new PullToRefresh([opt_el])
P2RComponent is a small component which checks the scroll position of a
given DOM element, and if it's in
an appropriate position, fires a REFRESH event for the parent component
to act upon. When the parent component is
done with refreshing, it should reset this P2RComponent with the
reset() method.


| Param | Type | Description |
| --- | --- | --- |
| [opt_el] | <code>Element</code> | Optional element to track its scroll. |

<a name="PullToRefresh+threshold"></a>

### pullToRefresh.threshold : <code>number</code>
Threshold value for the release action. Releases after this threshold will trigger a refresh.

**Kind**: instance property of <code>[PullToRefresh](#PullToRefresh)</code>
<a name="PullToRefresh+height"></a>

### pullToRefresh.height : <code>number</code>
Height of this component. This setting is used to offset the scroll view while refreshing.

**Kind**: instance property of <code>[PullToRefresh](#PullToRefresh)</code>
<a name="PullToRefresh+arrowOffset"></a>

### pullToRefresh.arrowOffset : <code>number</code>
Start position of the arrow. This is adjusted for a spring-like effect.

**Kind**: instance property of <code>[PullToRefresh](#PullToRefresh)</code>
<a name="Component+id"></a>

### pullToRefresh.id ⇒ <code>string</code>
The auto-generated, unique id of the [Component](#Component).

**Kind**: instance property of <code>[PullToRefresh](#PullToRefresh)</code>
<a name="Component+el"></a>

### pullToRefresh.el ⇒ <code>HTMLElement</code>
The DOM element of the [Component](#Component). This is a getter that first
checks whether the component has been rendered as a DOM element, and
returns the `HTMLElement` if so. If the component hasn't been rendered
yet, it looks for the element in the DOM. If it's still not yet in the
DOM, it renders the element to a DOM element and returns it accordingly.

**Kind**: instance property of <code>[PullToRefresh](#PullToRefresh)</code>
<a name="PullToRefresh+mappings"></a>

### pullToRefresh.mappings : <code>enum</code>
**Kind**: instance enum of <code>[PullToRefresh](#PullToRefresh)</code>
<a name="PullToRefresh+onShouldRefresh"></a>

### pullToRefresh.onShouldRefresh()
Triggered when the components decides a refresh action. This method should be overridden
to, for example, display a spinner animation during refresh.

**Kind**: instance method of <code>[PullToRefresh](#PullToRefresh)</code>
<a name="PullToRefresh+reset"></a>

### pullToRefresh.reset()
Resets the component state to default. This should be used to signal the
end of refreshing so that this component
can again check for pull to refresh.

**Kind**: instance method of <code>[PullToRefresh](#PullToRefresh)</code>
<a name="PullToRefresh+register"></a>

### pullToRefresh.register(scrollEl, [containerEl])
Registers an element to track its scroll. This can be used for lazily introducing an element to track.

**Kind**: instance method of <code>[PullToRefresh](#PullToRefresh)</code>

| Param | Type | Description |
| --- | --- | --- |
| scrollEl | <code>Element</code> | Element to track. |
| [containerEl] | <code>Element</code> | Element to offset during activity. |

<a name="PullToRefresh+checkShouldRefresh"></a>

### pullToRefresh.checkShouldRefresh()
If in an appropriate state, checks if the scroll position is right
and if so triggers a refresh event.

**Kind**: instance method of <code>[PullToRefresh](#PullToRefresh)</code>
<a name="Component+tagExtension_"></a>

### pullToRefresh.tagExtension_()
Provides template for populating the `id` field of a component.

Should not be overridden.

**Kind**: instance method of <code>[PullToRefresh](#PullToRefresh)</code>
**Access**: protected
<a name="Component+toString"></a>

### pullToRefresh.toString()
This method makes sure that users can conveniently include
[Component](#Component)s in the template of an owner component. Whenever a
[Component](#Component) is cast to a string, we calculate the template and
return it.

Notice that this is only a template, and does not correspond to the
actual [Component](#Component) instance. In other words, one can't move a
[Component](#Component) instance from a parent to a new parent simply by using
its template in the new parent.

**Kind**: instance method of <code>[PullToRefresh](#PullToRefresh)</code>
<a name="Component+$$"></a>

### pullToRefresh.$$(selector) ⇒ <code>Array.&lt;!Element&gt;</code>
Given a query selector, returns an array of child `Element`s of this
[Component](#Component) or an empty array if no results are found. This is a
wrapper around `el.querySelectorAll`, and conveniently returns an array
instead of a `NodeList`, so all array operations work.

**Kind**: instance method of <code>[PullToRefresh](#PullToRefresh)</code>
**Returns**: <code>Array.&lt;!Element&gt;</code> - The list of child `Element`s or an empty list

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector to retrieve child `Element`s |

<a name="Component+$"></a>

### pullToRefresh.$(selector) ⇒ <code>Element</code>
Given a query selector, returns the first child `Element` of this
[Component](#Component) or null if no results are found or the
[Component](#Component) hasn't been rendered yet. This is a wrapper around
`el.querySelector`.

**Kind**: instance method of <code>[PullToRefresh](#PullToRefresh)</code>

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector |

<a name="Component+render"></a>

### pullToRefresh.render(rootEl, [opt_index]) ⇒ <code>boolean</code>
Renders the [Component](#Component) into a given parent DOM element and returns
the result. May be called with an optional index to indicate where the
DOM element of this [Component](#Component) should be inserted in the parent.

**Kind**: instance method of <code>[PullToRefresh](#PullToRefresh)</code>
**Returns**: <code>boolean</code> - Whether the component is rendered. Note that it might
have already been rendered, not as a direct result of this call to
[component.render()](#Component+render).

| Param | Type | Description |
| --- | --- | --- |
| rootEl | <code>Element</code> | Root element to render this component in. |
| [opt_index] | <code>number</code> | The index of this component within the parent component. This may be used to render a new child before an existing child in the parent. |

<a name="Component+onAfterRender"></a>

### pullToRefresh.onAfterRender()
This method is called after a render process either as a direct result
of a [component.render()](#Component+render) call or after the
template of this component is inserted into the DOM.

Subclasses should override this method for tasks that should be done
when the [Component](#Component) is in the document.

**Kind**: instance method of <code>[PullToRefresh](#PullToRefresh)</code>
**Overrides**: <code>[onAfterRender](#Component+onAfterRender)</code>
<a name="Component+template"></a>

### pullToRefresh.template() ⇒ <code>string</code>
Default template for [Component](#Component)s. Returns an empty `<div>` by
default and should be overridden to provide actual HTML templates.

A template can also contain another [Component](#Component) directly, as in the
example below. This is a very handy way of rendering component
hierarchies.

**Kind**: instance method of <code>[PullToRefresh](#PullToRefresh)</code>
**Overrides**: <code>[template](#Component+template)</code>
**Example**
```js
template() {
    this.buttonWithLabel = new ButtonWithLabel();

    return `
    <div>
        <h1>Label</h1>
        ${this.buttonWithLabel}
    </div>
    `;
}
```
<a name="Component+dispose"></a>

### pullToRefresh.dispose()
This method should be called when this [Component](#Component) is being
removed.

Make sure to override this method in your [Component](#Component)s if
they have side effects that should be cleared, e.g. removing event
listeners, and make sure to call `super()`.

The base implementation here removes all event listeners attached to this
[Component](#Component) and also removes the [Component](#Component) from the
[ComponentManager](ComponentManager). Finally, it removes the DOM element from the
document.

**Kind**: instance method of <code>[PullToRefresh](#PullToRefresh)</code>
**Overrides**: <code>[dispose](#Component+dispose)</code>
<a name="Sidebar"></a>

## Sidebar ⇐ <code>[Component](#Component)</code>
**Kind**: global class
**Extends**: <code>[Component](#Component)</code>

* [Sidebar](#Sidebar) ⇐ <code>[Component](#Component)</code>
    * [.vm](#Sidebar+vm)
    * [.id](#Component+id) ⇒ <code>string</code>
    * [.el](#Component+el) ⇒ <code>HTMLElement</code>
    * [.mappings](#Sidebar+mappings) : <code>enum</code>
    * [.onSidebarItemTap(e)](#Sidebar+onSidebarItemTap)
    * [.template_items()](#Sidebar+template_items) ⇒ <code>string</code>
    * [.tagExtension_()](#Component+tagExtension_)
    * [.toString()](#Component+toString)
    * [.$$(selector)](#Component+$$) ⇒ <code>Array.&lt;!Element&gt;</code>
    * [.$(selector)](#Component+$) ⇒ <code>Element</code>
    * [.render(rootEl, [opt_index])](#Component+render) ⇒ <code>boolean</code>
    * [.onAfterRender()](#Component+onAfterRender)
    * [.template()](#Component+template) ⇒ <code>string</code>
    * [.dispose()](#Component+dispose)

<a name="Sidebar+vm"></a>

### sidebar.vm
**Kind**: instance property of <code>[Sidebar](#Sidebar)</code>
**Export**:
<a name="Component+id"></a>

### sidebar.id ⇒ <code>string</code>
The auto-generated, unique id of the [Component](#Component).

**Kind**: instance property of <code>[Sidebar](#Sidebar)</code>
<a name="Component+el"></a>

### sidebar.el ⇒ <code>HTMLElement</code>
The DOM element of the [Component](#Component). This is a getter that first
checks whether the component has been rendered as a DOM element, and
returns the `HTMLElement` if so. If the component hasn't been rendered
yet, it looks for the element in the DOM. If it's still not yet in the
DOM, it renders the element to a DOM element and returns it accordingly.

**Kind**: instance property of <code>[Sidebar](#Sidebar)</code>
<a name="Sidebar+mappings"></a>

### sidebar.mappings : <code>enum</code>
Dom mapping.

**Kind**: instance enum of <code>[Sidebar](#Sidebar)</code>
<a name="Sidebar+onSidebarItemTap"></a>

### sidebar.onSidebarItemTap(e)
Dispatches a switch view event to listeners and toggles the sidebar of the view manager that
is responsible for this sidebar.

**Kind**: instance method of <code>[Sidebar](#Sidebar)</code>

| Param | Type | Description |
| --- | --- | --- |
| e | <code>Object</code> | Tap event. |

<a name="Sidebar+template_items"></a>

### sidebar.template_items() ⇒ <code>string</code>
**Kind**: instance method of <code>[Sidebar](#Sidebar)</code>
**Returns**: <code>string</code> - Returns the items for the sidebar.
<a name="Component+tagExtension_"></a>

### sidebar.tagExtension_()
Provides template for populating the `id` field of a component.

Should not be overridden.

**Kind**: instance method of <code>[Sidebar](#Sidebar)</code>
**Access**: protected
<a name="Component+toString"></a>

### sidebar.toString()
This method makes sure that users can conveniently include
[Component](#Component)s in the template of an owner component. Whenever a
[Component](#Component) is cast to a string, we calculate the template and
return it.

Notice that this is only a template, and does not correspond to the
actual [Component](#Component) instance. In other words, one can't move a
[Component](#Component) instance from a parent to a new parent simply by using
its template in the new parent.

**Kind**: instance method of <code>[Sidebar](#Sidebar)</code>
<a name="Component+$$"></a>

### sidebar.$$(selector) ⇒ <code>Array.&lt;!Element&gt;</code>
Given a query selector, returns an array of child `Element`s of this
[Component](#Component) or an empty array if no results are found. This is a
wrapper around `el.querySelectorAll`, and conveniently returns an array
instead of a `NodeList`, so all array operations work.

**Kind**: instance method of <code>[Sidebar](#Sidebar)</code>
**Returns**: <code>Array.&lt;!Element&gt;</code> - The list of child `Element`s or an empty list

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector to retrieve child `Element`s |

<a name="Component+$"></a>

### sidebar.$(selector) ⇒ <code>Element</code>
Given a query selector, returns the first child `Element` of this
[Component](#Component) or null if no results are found or the
[Component](#Component) hasn't been rendered yet. This is a wrapper around
`el.querySelector`.

**Kind**: instance method of <code>[Sidebar](#Sidebar)</code>

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector |

<a name="Component+render"></a>

### sidebar.render(rootEl, [opt_index]) ⇒ <code>boolean</code>
Renders the [Component](#Component) into a given parent DOM element and returns
the result. May be called with an optional index to indicate where the
DOM element of this [Component](#Component) should be inserted in the parent.

**Kind**: instance method of <code>[Sidebar](#Sidebar)</code>
**Returns**: <code>boolean</code> - Whether the component is rendered. Note that it might
have already been rendered, not as a direct result of this call to
[component.render()](#Component+render).

| Param | Type | Description |
| --- | --- | --- |
| rootEl | <code>Element</code> | Root element to render this component in. |
| [opt_index] | <code>number</code> | The index of this component within the parent component. This may be used to render a new child before an existing child in the parent. |

<a name="Component+onAfterRender"></a>

### sidebar.onAfterRender()
This method is called after a render process either as a direct result
of a [component.render()](#Component+render) call or after the
template of this component is inserted into the DOM.

Subclasses should override this method for tasks that should be done
when the [Component](#Component) is in the document.

**Kind**: instance method of <code>[Sidebar](#Sidebar)</code>
<a name="Component+template"></a>

### sidebar.template() ⇒ <code>string</code>
Default template for [Component](#Component)s. Returns an empty `<div>` by
default and should be overridden to provide actual HTML templates.

A template can also contain another [Component](#Component) directly, as in the
example below. This is a very handy way of rendering component
hierarchies.

**Kind**: instance method of <code>[Sidebar](#Sidebar)</code>
**Overrides**: <code>[template](#Component+template)</code>
**Example**
```js
template() {
    this.buttonWithLabel = new ButtonWithLabel();

    return `
    <div>
        <h1>Label</h1>
        ${this.buttonWithLabel}
    </div>
    `;
}
```
<a name="Component+dispose"></a>

### sidebar.dispose()
This method should be called when this [Component](#Component) is being
removed.

Make sure to override this method in your [Component](#Component)s if
they have side effects that should be cleared, e.g. removing event
listeners, and make sure to call `super()`.

The base implementation here removes all event listeners attached to this
[Component](#Component) and also removes the [Component](#Component) from the
[ComponentManager](ComponentManager). Finally, it removes the DOM element from the
document.

**Kind**: instance method of <code>[Sidebar](#Sidebar)</code>
<a name="TabView"></a>

## TabView ⇐ <code>[View](#View)</code>
**Kind**: global class
**Extends**: <code>[View](#View)</code>

* [TabView](#TabView) ⇐ <code>[View](#View)</code>
    * [.views](#TabView+views) : <code>Array.&lt;!View&gt;</code>
    * [.index](#View+index) : <code>number</code>
    * [.supportsBackGesture](#View+supportsBackGesture) : <code>boolean</code>
    * [.hasSidebar](#View+hasSidebar) : <code>boolean</code>
    * [.id](#Component+id) ⇒ <code>string</code>
    * [.el](#Component+el) ⇒ <code>HTMLElement</code>
    * [.mappings](#TabView+mappings) : <code>enum</code>
    * [.onItemTap(e)](#TabView+onItemTap)
    * [.activateItem(index)](#TabView+activateItem)
    * [.activateItemByName(name)](#TabView+activateItemByName)
    * [.deactivateActiveItem()](#TabView+deactivateActiveItem)
    * [.template_items()](#TabView+template_items) ⇒ <code>string</code>
    * [.render(rootEl, [opt_index])](#Component+render) ⇒ <code>boolean</code>
    * [.onAfterRender()](#Component+onAfterRender)
    * [.onActivation()](#View+onActivation)
    * [.template()](#Component+template) ⇒ <code>string</code>
    * [.tagExtension_()](#Component+tagExtension_)
    * [.toString()](#Component+toString)
    * [.$$(selector)](#Component+$$) ⇒ <code>Array.&lt;!Element&gt;</code>
    * [.$(selector)](#Component+$) ⇒ <code>Element</code>
    * [.dispose()](#Component+dispose)

<a name="TabView+views"></a>

### tabView.views : <code>Array.&lt;!View&gt;</code>
**Kind**: instance property of <code>[TabView](#TabView)</code>
<a name="View+index"></a>

### tabView.index : <code>number</code>
View index in z-axis. This is used as the Z-value for initial translate3d
CSS declaration.

**Kind**: instance property of <code>[TabView](#TabView)</code>
<a name="View+supportsBackGesture"></a>

### tabView.supportsBackGesture : <code>boolean</code>
Determines whether the view should support back gestures to
go back in history of a [ViewManager](#ViewManager).

**Kind**: instance property of <code>[TabView](#TabView)</code>
<a name="View+hasSidebar"></a>

### tabView.hasSidebar : <code>boolean</code>
Determines whether the view allows swipe / drag gestures to reveal an
associated sidebar. This lets the view manager orchestrate the touch gestures
for revealing the sidebar menu.

**Kind**: instance property of <code>[TabView](#TabView)</code>
<a name="Component+id"></a>

### tabView.id ⇒ <code>string</code>
The auto-generated, unique id of the [Component](#Component).

**Kind**: instance property of <code>[TabView](#TabView)</code>
<a name="Component+el"></a>

### tabView.el ⇒ <code>HTMLElement</code>
The DOM element of the [Component](#Component). This is a getter that first
checks whether the component has been rendered as a DOM element, and
returns the `HTMLElement` if so. If the component hasn't been rendered
yet, it looks for the element in the DOM. If it's still not yet in the
DOM, it renders the element to a DOM element and returns it accordingly.

**Kind**: instance property of <code>[TabView](#TabView)</code>
<a name="TabView+mappings"></a>

### tabView.mappings : <code>enum</code>
Dom mappings.

**Kind**: instance enum of <code>[TabView](#TabView)</code>
<a name="TabView+onItemTap"></a>

### tabView.onItemTap(e)
**Kind**: instance method of <code>[TabView](#TabView)</code>

| Param | Type | Description |
| --- | --- | --- |
| e | <code>Object</code> | Item touch event handler. |

<a name="TabView+activateItem"></a>

### tabView.activateItem(index)
Adds active class to item.

**Kind**: instance method of <code>[TabView](#TabView)</code>

| Param | Type | Description |
| --- | --- | --- |
| index | <code>number</code> | Index of the item to be active. |

<a name="TabView+activateItemByName"></a>

### tabView.activateItemByName(name)
Activates a tab bar item with a given name. If an item for the given the name isn't found, does nothing.

**Kind**: instance method of <code>[TabView](#TabView)</code>

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name for the tab bar item. |

<a name="TabView+deactivateActiveItem"></a>

### tabView.deactivateActiveItem()
Removes active class of active item.

**Kind**: instance method of <code>[TabView](#TabView)</code>
<a name="TabView+template_items"></a>

### tabView.template_items() ⇒ <code>string</code>
**Kind**: instance method of <code>[TabView](#TabView)</code>
**Returns**: <code>string</code> - Template for tab bar items.
<a name="Component+render"></a>

### tabView.render(rootEl, [opt_index]) ⇒ <code>boolean</code>
Renders the [Component](#Component) into a given parent DOM element and returns
the result. May be called with an optional index to indicate where the
DOM element of this [Component](#Component) should be inserted in the parent.

**Kind**: instance method of <code>[TabView](#TabView)</code>
**Returns**: <code>boolean</code> - Whether the component is rendered. Note that it might
have already been rendered, not as a direct result of this call to
[component.render()](#Component+render).

| Param | Type | Description |
| --- | --- | --- |
| rootEl | <code>Element</code> | Root element to render this component in. |
| [opt_index] | <code>number</code> | The index of this component within the parent component. This may be used to render a new child before an existing child in the parent. |

<a name="Component+onAfterRender"></a>

### tabView.onAfterRender()
This method is called after a render process either as a direct result
of a [component.render()](#Component+render) call or after the
template of this component is inserted into the DOM.

Subclasses should override this method for tasks that should be done
when the [Component](#Component) is in the document.

**Kind**: instance method of <code>[TabView](#TabView)</code>
**Overrides**: <code>[onAfterRender](#Component+onAfterRender)</code>
<a name="View+onActivation"></a>

### tabView.onActivation()
This method is called after the view is activated by a ViewManager, i.e.,
either `pull`ed or set as the current view using
[setCurrentView](#ViewManager+setCurrentView).

Subclasses should override this method for tasks that should be done
when the View is in viewport, such as updating information, etc.

**Kind**: instance method of <code>[TabView](#TabView)</code>
<a name="Component+template"></a>

### tabView.template() ⇒ <code>string</code>
Default template for [Component](#Component)s. Returns an empty `<div>` by
default and should be overridden to provide actual HTML templates.

A template can also contain another [Component](#Component) directly, as in the
example below. This is a very handy way of rendering component
hierarchies.

**Kind**: instance method of <code>[TabView](#TabView)</code>
**Overrides**: <code>[template](#Component+template)</code>
**Example**
```js
template() {
    this.buttonWithLabel = new ButtonWithLabel();

    return `
    <div>
        <h1>Label</h1>
        ${this.buttonWithLabel}
    </div>
    `;
}
```
<a name="Component+tagExtension_"></a>

### tabView.tagExtension_()
Provides template for populating the `id` field of a component.

Should not be overridden.

**Kind**: instance method of <code>[TabView](#TabView)</code>
**Access**: protected
<a name="Component+toString"></a>

### tabView.toString()
This method makes sure that users can conveniently include
[Component](#Component)s in the template of an owner component. Whenever a
[Component](#Component) is cast to a string, we calculate the template and
return it.

Notice that this is only a template, and does not correspond to the
actual [Component](#Component) instance. In other words, one can't move a
[Component](#Component) instance from a parent to a new parent simply by using
its template in the new parent.

**Kind**: instance method of <code>[TabView](#TabView)</code>
<a name="Component+$$"></a>

### tabView.$$(selector) ⇒ <code>Array.&lt;!Element&gt;</code>
Given a query selector, returns an array of child `Element`s of this
[Component](#Component) or an empty array if no results are found. This is a
wrapper around `el.querySelectorAll`, and conveniently returns an array
instead of a `NodeList`, so all array operations work.

**Kind**: instance method of <code>[TabView](#TabView)</code>
**Returns**: <code>Array.&lt;!Element&gt;</code> - The list of child `Element`s or an empty list

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector to retrieve child `Element`s |

<a name="Component+$"></a>

### tabView.$(selector) ⇒ <code>Element</code>
Given a query selector, returns the first child `Element` of this
[Component](#Component) or null if no results are found or the
[Component](#Component) hasn't been rendered yet. This is a wrapper around
`el.querySelector`.

**Kind**: instance method of <code>[TabView](#TabView)</code>

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | Selector |

<a name="Component+dispose"></a>

### tabView.dispose()
This method should be called when this [Component](#Component) is being
removed.

Make sure to override this method in your [Component](#Component)s if
they have side effects that should be cleared, e.g. removing event
listeners, and make sure to call `super()`.

The base implementation here removes all event listeners attached to this
[Component](#Component) and also removes the [Component](#Component) from the
[ComponentManager](ComponentManager). Finally, it removes the DOM element from the
document.

**Kind**: instance method of <code>[TabView](#TabView)</code>
 …/dashersw/erste   master ● 