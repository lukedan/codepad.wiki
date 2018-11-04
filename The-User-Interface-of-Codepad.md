Codepad's user interface is composed of *elements*, also called 'controls' or 'widgets' in other GUI toolkits. All elements are managed by `codepad::ui::manager`. The elements are organized as a forest, of which each tree's root is a `window`. Each element has zero or one parent, while only `panel`s can have children. At any time there's at most one element that has keyboard focus.

# Element layout
The layout of an element is controlled by a set of attributes: `size` (including `width` and `height`), `width_allocation`, `height_allocation`, `margin`, `anchor`, and `padding`. A panel has complete control over its children's layout. `padding` is specified in pixels and determines the *client area* of an element. Specifically, after the layout of an element has been calculated, its client area is obtained by 'shrinking' its layout in all four directions by its `padding`. All other attributes together are used by an element's parent to determine its layout.

## Layout calculation in `panel_base`
In a `panel_base`, horizontal layout and vertical layout are calculated separately, and for each orientation the client area is split into three parts: the space before the element, the space the element occupies, and the space after the element. The space before and after the element is controlled by `margin` and `anchor`, while the space the element occupies is controlled by `size` and `width/height_allocation`. The size of each part is controlled by a value and a mode, which can be either `fixed` or `proportion`. If the mode is `fixed`, then the value specifies the size of that part in pixels. The area remaining after allocating all `fixed` parts is distributed proportionally among all `proportion` parts. These rules may slightly change for derived `panel` types.

**Example 1:** Suppose the three parts are `(1, proportion)`, `(20, fixed)`, and `(1, proportion)`, then the element will be centered, and will be twenty pixels wide (or high). `(5, proportion)`, `(20, fixed)`, and `(5, proportion)` will yield the exact same result.

**Example 2:** Suppose the three parts are `(5, fixed)`, `(1, proportion)`, and `(5, fixed)`, then the element will stretch to cover most of the space, with a five-pixel wide margin on each side.

When specifying the layout parameters of an element, it's important to ensure that the sum of all `proportion` parts is not zero, otherwise layout calculation may produce `NaN`s and the element may not be displayed properly. (However, some efforts have been made to make this more convenient. For `panel`s, if there's only one `proportion` part, leaving it to zero should not be much of a problem.)

## The `automatic` mode
The size of an element has a special mode, `automatic`. When `width_allocation` or `height_allocation` is set to this mode, the element's `size` will be ignored, and the `get_desired_width()` or `get_desired_height()` function of that element will be called to obtain the value that's actually used. It will still be a value and a mode that's either `fixed` or `proportion`, but it usually accounts for the element's contents and that only.

# Element classes and states
Each element has a class (referred to later as *element class*), which is independent of its actual C++ class. The element class is specified upon creation and cannot be changed afterwards. Each element class is associated with a set of hotkeys, a *visual configuration* that determines its appearance, and an *arrangement configuration* that determines its layout. Each element also has a set of individual states (referred to later as *element states*) that influences how visual configurations and arrangement configurations work. These states are divided into two types: _passive_ and _configuration_. Passive element states are only changed by the user's actions, while configuration element states can be changed by arrangement configurations and by code.

## Hotkeys
Hotkeys are straightforward: when a key is pressed, all elements on the path from the focused element to the root are checked for matching hotkeys, using the sets of hotkeys associated with the element class of each element. If a match is found, the associated function is called, with the element where the match is found as a parameter; otherwise, the event is forwarded as a normal key press event.

## Visual configurations
Each visual configuration is composed of multiple visual state configurations, only one of which is used at a certain time for an element. Each visual state configuration corresponds to one or more element states, and is composed of multiple layers, rendered as the background of an element. Each layer has a set of attributes, some of which can be animated. An element keeps the previous states of its visual state configuration when its element state changes, allowing for smooth transition of appearance between element states using animations.

## Arrangement configurations
There are mainly three types of elements:

1. Those that function individually to provide a minimum unit of functionality, such as `button` and `label`.
2. Those that host other elements and layout its children in a particular way, such as `panel` and `stack_panel`.
3. Those composed of other elements to provide higher-level functionalities, such as `scrollbar`, `tab_host`, and `codebox`.

For the first and second types of elements, their arrangement configurations specify the parameters that determine its layout. These configurations essentially specify the layout parameters of all elements of corresponding element classes, which **cannot be changed** for individual elements. Consequently, this is less useful in practice. One useful case is defining a generic class and having other classes inherit from it to have a common set of behaviors.

For the third type of elements (referred to later as *composite elements*), their arrangement configurations specify not only their own layout, but also what their children are, the children's layout, and configuration element states that should be set for each child. That is, it specifies the C++ classes, element classes, configuration element states, and layout overrides of an element's descendants. The complete subtree of elements is then composed of the root element, the elements specified by its arrangement configuration, and the subtrees specified by arrangement configurations of all bottom-level elements in the arrangement configuration of the root element. Each intermediate element in the arrangement configuration must be of C++ type `panel` or a type derived from it.

Layout parameters are specified in a way similar to that of visual configuration: each element state can have its own set of parameters, and some parameters can be animated between element states.

### Roles
Each element in arrangement configurations, except for root elements, can be specified with a *role*. For composite elements, they may require that elements with certain types and roles be present in their descendants. For example, the class `scrollbar` requires a `scrollbar_drag_button` with role `drag_button`, and two `button`s with roles `page_up_button` and `page_down_button`. Some roles are mandatory while others are optional.
