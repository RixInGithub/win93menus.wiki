So, how are we going to document... *Menubars*? After all, there is no other reliable conte- SOURCE. CODE.

Yes, I did read all of that. I read from Explorer's code, why're you asking (that is a proper word according to Quora)?

I am going to list *all* of the items currently available for menus, submenus, and everything in the topic! Feel free to make, an, I dunno, a pull request or something in here? If you can't do that (my bad), post an issue about what you want to edit. I'll edit it in myself then, I suppose.

# `MenuArr`
Everything begins from here. `MenuArr`'s name came from the [official docs](https://www.windows93.net/docs/) of WINDOWS93.

The `MenuArr` is actually just an array (`[...]`) with objects that follow a syntax. From now on, the objects are going to be referenced as
# `MenuItem`
This name popped from my mind. `MenuItem`s are just simple JSON objects (`{...}`) with a strict syntax. I don't know if any of these are optional, but I think your common sense should help.

Likely ordered by alphabetical order.

**WARNING**: Items other than actions or submenus aren't documented well.
## `MenuItem.name`
`name` must be a human-readable string for the menu label that appears on (sub)menus.

Setting `name` strictly to `"---"` would make other items irrelevant and turns the item to a separator.
## `MenuItem.action`
`action` must be a function.
## `MenuItem.items`
I don't think this'd behave well together with `action`. Nevertheless, `items` should be an instance of `MenuArr` with other `MenuItem`s.

Can also be a function that returns a proper `MenuArr`
## `MenuItem.disabled`
Either a function that *returns a boolean* or a simple boolean.
## `MenuItem.key`
Not sure if WINDOWS93 will actually listen for key presses and trigger the action, but `key` should be a lowercase string. I don't know; maybe Janken was lazy to type the values with a proper case? WINDOWS93 automatically changes the case nevertheless.

Combinations are made by separating the keys with a `+`

### Syntax
|Key|Human-readable equivalent|
|-:|:-|
|`ctrl`|[Control]/[⌘]|
|`shift`|[Shift]|
|Letters from `a` to `z`|The key. For example, if the key is `a`, equivalent would be [A].|
|`del`|[Delete]|
|From `f1` to `f12` (could be to `f24` too)|Same as the letters; just read the key.|
||| <!-- Please don't remove this. It makes the table nicer. -->
### Theorized key syntax
**WARNING**: None of the following keys are guaranteed to work in practice. All of these are theoretical and strategically thought up.
|Key|Human-readable equivalent|
|-:|:-|
|`alt`|[Alt]|
|`0`-`9`|The number.|
|`=`|[=]|
|`-`|[-]|
|`<grave key>`|[\`]|
## `MenuItem.checked`
Only relevant if `checkbox` or `radio` set to `true`. Boolean. Likely could be a function too.
## `MenuItem.checkbox`
Function that returns a boolean or boolean
## `MenuItem.radio`
Same as `checkbox`. Instead of making the item a checkbox or a submenu, it'll be a `type="radio"`

# End
The end! Nothing else to append here. If you find something else through some source code, make an issue/pull request about it. I'd very grateful.