- [:shark: Screen readers](#org252a18f)
  - [:loud\_sound: VoiceOver](#org3a0624b)
    - [:world\_map: Navigating elements](#org430d66a)
    - [:books: References](#orga1ac604)
- [:warning: JSX-a11y warnings](#org4c8b19a)
  - [ARIA to the rescue](#org2b5a134)
  - ["Anchor used as a button"](#org4f7adf1)
  - ["Need keyboard listeners" + "Require a role"](#orgdd91e71)
    - [Option 1: Add role and onKeyPress](#orgb4685fd)
    - [Option 2: Make into a `<button>`](#orge6ab89c)
- [🍑 Low-hanging fruits](#org8693eac)
  - [GUIDELINE 1.1: PROVIDE TEXT ALTERNATIVES](#org6e7013f)
    - [`<img alt="">`](#orgb407d40)
    - [`<input name="">`](#orgda948e8)
    - [References](#orgecbb570)



<a id="org252a18f"></a>

# :shark: Screen readers

-   The auditory interface through which people with visual impairments (VI) interact with their electronic devices, and the web.
    -   ❎ 💻:eye:
    -   ✅ :loud\_sound::ear:
-   JAWS (hence the :shark:) and NVDA on Windows; VoiceOver on OS X.


<a id="org3a0624b"></a>

## :loud\_sound: VoiceOver

ON/OFF: `Cmd-F5`

VO modifier: `Caps Lock` / `Ctrl-Option`

Help: `VO-H`

Rotor: `VO-U`


<a id="org430d66a"></a>

### :world\_map: Navigating elements

Activate Quick Nav by pressing the left and right arrow keys at the same time. Then navigate using the left and right arrow keys.


<a id="orga1ac604"></a>

### :books: References

[Chapter 5 of official VoiceOver guide: Navigating Content](https://www.apple.com/voiceover/info/guide/_1133.html)


<a id="org4c8b19a"></a>

# :warning: JSX-a11y warnings

What do all those "jsx-a11y" warnings mean when you run eslint?

```
169:13  warning  Visible, non-interactive elements with click handlers must have at least one keyboard listener       jsx-a11y/click-events-have-key-events
169:13  warning  Static HTML elements with event handlers require a role                                              jsx-a11y/no-static-element-interactions
169:13  warning  Anchor used as a button. Anchors are primarily expected to navigate. Use the button element instead  jsx-a11y/anchor-is-valid
```


<a id="org2b5a134"></a>

## ARIA to the rescue

ARIA (Accessibile Rich Internet Applications): Standardized, easy as pie, and has no JavaScript coding overhead :100::pray: It is used to map the DOM tree to the AOM (Accessibility Object Model) tree:

![overview of how everything ties together](http://wicg.github.io/aom/images/DOM-a11y-tree.png)

For more details, here's a [super awesome explanation of the AOM](http://wicg.github.io/aom/explainer.html).


<a id="org4f7adf1"></a>

## "Anchor used as a button"

-   Anchor used as a button. Anchors are primarily expected to navigate. Use the button element instead **jsx-a11y/anchor-is-valid**

All of these warnings actually have detailed Markdown documents describing their motivations and solutions &#x2013; [the entire directory of rules](https://github.com/evcohen/eslint-plugin-jsx-a11y/tree/master/docs/rules) is in the eslint-plugin-jsx-a11y repository. For example, here's [the document for anchor-is-valid](https://github.com/evcohen/eslint-plugin-jsx-a11y/blob/master/docs/rules/anchor-is-valid.md).

E.g. line 211 in `/opt/honey/src/components/headers/Navbar.js`

```html
<a
  className="u-pointer"
  id="navbarLogoutLink"
  onClick={this.onLogout}
>
```

Don't abuse `<a>`! Just use `<button>`.

```html
<button
  className="u-pointer"
  id="navbarLogoutLink"
  onClick={this.onLogout}
>
```


<a id="orgdd91e71"></a>

## "Need keyboard listeners" + "Require a role"

The following two warnings usually go hand-in-hand :two\_women\_holding\_hands::

-   Visible, non-interactive elements with click handlers must have at least one keyboard listener **jsx-a11y/click-events-have-key-events**
-   Static HTML elements with event handlers require a role **jsx-a11y/no-static-element-interactions**

e.g. `ProductCard.js`

```html
<div className={buttonClassName} onClick={onClick}>
  <FormattedMessage id={message} />
</div>
```


<a id="orgb4685fd"></a>

### Option 1: Add role and onKeyPress

```html
<div role="button" className={buttonClassName} onClick={onClick} onKeyPress={onClick}>
  <FormattedMessage id={message} />
</div>
```

`onClick` function needs to be modified to check for the key event -- generally for buttons to submit the button upon spacebar or return key.

1.  Also needs to be made focusable with `tabIndex="0"` (the [no-noninteractive-tabindex Markdown doc](https://github.com/evcohen/eslint-plugin-jsx-a11y/blob/master/docs/rules/no-noninteractive-tabindex.md) for more details).

    Otherwise this new error pops up:
    
    ```
    Elements with the 'button' interactive role must be focusable                                   jsx-a11y/interactive-supports-focus
    ```


<a id="orge6ab89c"></a>

### Option 2: Make into a `<button>`

Vanilla buttons have keypress handlers baked in already!

```html
<button className={buttonClassName} onClick={onClick}>
  <FormattedMessage id={message} />
</button>
```

(But this screwed the CSS up a bit so you'll have to fix that.)


<a id="org8693eac"></a>

# 🍑 Low-hanging fruits

Web Content Accessibility Guidelines (WCAG) 2.0 defines how to make Web content more accessible to people with disabilities.


<a id="org6e7013f"></a>

## GUIDELINE 1.1: PROVIDE TEXT ALTERNATIVES


<a id="orgb407d40"></a>

### `<img alt="">`

Native elements are implicitly mapped to accessibility API's. For example, an `<img>` element will automatically be mapped to an accessibility node with a role of `"image"` and a label based on the `alt` attribute (if present).

![how img maps to accessibility API](http://wicg.github.io/aom/images/a11y-node-img.png)

What happens with the screen reader if no `alt` attribute is specified?


<a id="orgda948e8"></a>

### `<input name="">`

```html
Email: <input type="text" name="email">
```


<a id="orgecbb570"></a>

### References

[More information on guideline 1.1](http://www.oneguidelineaday.com/principle-1-perceivable/guideline-11-provide-text-alternatives/)
