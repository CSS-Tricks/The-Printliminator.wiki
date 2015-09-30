## Language support

* As of this writing, only English is available.
* If you are willing and able, please provide the translations for a language.
* Learn more about [Chrome i18n locales here](https://developer.chrome.com/extensions/i18n#overview-locales).
* You can also contribute by going through [Transifex](https://www.transifex.com/css-tricks/the-printliminator/). You will need to register, and sorry, no payments are made, we're all just supporting open-source projects.

### Details

* First, download the [`messages.json` file](https://github.com/CSS-Tricks/The-Printliminator/tree/master/_locales/en/messages.json) from the `_locales/en` folder, or copy the script at the bottom of this page.
* Each translation is split into four lines:

    ```js
    "undoLast" : {
      "message" : "Undo<br>Last",
      "description" : "Undo the last action"
    },
    ```

  * The first line (`"undoLast"`) is the "key" and *should not* be modified!
  * The text to the right of `"message"` is all that needs to be translated - `"Undo<br>Last"`. Notice that the content includes an HTML break (`<br>`) which is needed in this case to maintain the width of the buttons. You may need to include this to keep the buttons from overflowing.
  * Do not change the `"description"` or `"Undo the last action"`. That is provided to help you with the translation, it is never seen by users of this extension!
* Yes, it is a lot of work, but there is no time limit and you will be providing a service to native language users that do not speak English.
* Once completed, either paste the modified file into a new issue, or if you know how to use Git, send us a pull request.
* Then sit back and feel awesome!

### `_locales/en/message.json` (English)

```js
{
  "printliminatorName" : {
    "message" : "The Printliminator",
    "description" : "Extension name"
  },
  "printliminatorDescription" : {
    "message" : "A simple tool to make websites print better.",
    "description" : "Extension Description"
  },
  "commandButtons" : {
    "message" : "Other Useful Superpowers",
    "description" : "Command buttons: undo, stylize, remove graphics & print"
  },
  "clickToRemove" : {
    "message" : "Just click stuff on page to remove",
    "description" : "Click highlight to remove item"
  },
  "altClickRemove" : {
    "message" : "Alt-click to remove opposite",
    "description" : "Alt-click highlight to remove everything expect the item"
  },
  "undoLast" : {
    "message" : "Undo<br>Last",
    "description" : "Undo the last action"
  },
  "addStylize" : {
    "message" : "Add Print<br>Styles",
    "description" : "Add print stylesheet"
  },
  "removeGraphics" : {
    "message" : "Remove<br>Graphics",
    "description" : "Removes all images, iframes and video from the page"
  },
  "sendToPrint" : {
    "message" : "Send to<br>print",
    "description" : "Print the page"
  },
  "viewKeyboardCommands" : {
    "message" : "View Keyboard Commands",
    "description" : "Open a list of keyboard commands"
  },
  "keyColumn" : {
    "message" : "Key",
    "description" : "Key name column"
  },
  "descriptionColumn" : {
    "message" : "Description",
    "description" : "Description of key action"
  },
  "orText" : {
    "message" : "or",
    "description" : "or text"
  },
  "keyPageUp" : {
    "message" : "PageUp",
    "description" : "Page up key"
  },
  "keyUpArrow" : {
    "message" : "Up Arrow",
    "description" : "Up arrow key text added to title"
  },
  "upDescription" : {
    "message" : "Find wrapper of highlighted box",
    "description" : "Find parent element of current highlight"
  },
  "keyPageDown" : {
    "message" : "PageDown",
    "description" : "Page down key"
  },
  "keyDownArrow" : {
    "message" : "Down Arrow",
    "description" : "Down arrow key text added to title"
  },
  "downDescription" : {
    "message" : "Find content of highlighted box",
    "description" : "Find first visible child element of highlight"
  },
  "keyRightArrow" : {
    "message" : "Right Arrow",
    "description" : "Right arrow text added to title"
  },
  "rightDescription" : {
    "message" : "Find next box inside same wrapper",
    "description" : "Find next visible sibling element of highlight"
  },
  "keyLeftArrow" : {
    "message" : "Left Arrow",
    "description" : "Left arrow text added to title"
  },
  "leftDescription" : {
    "message" : "Find previous box inside same wrapper",
    "description" : ""
  },
  "keyEnter" : {
    "message" : "Enter",
    "description" : "Press enter to remove highlight"
  },
  "removeHighlight" : {
    "message" : "Remove the highlighted box",
    "description" : "Remove highlighted box"
  },
  "keyBackspace" : {
    "message" : "Backspace",
    "description" : "Press backspace to undo last action"
  },
  "undoAction" : {
    "message" : "Undo last action",
    "description" : "Undo last action"
  },
  "keyNumpad" : {
    "message" : "Numpad",
    "description" : "Numpad key text description"
  },
  "keyNumpadPlus" : {
    "message" : "Numpad Plus",
    "description" : "Numpad+ key"
  },
  "fontUp" : {
    "message" : "Increase font-size by 1",
    "description" : "Use keyNumpad+ to increase font size"
  },
  "keyNumpadMinus" : {
    "message" : "Numpad Minus",
    "description" : "Numpad- key"
  },
  "fontDown" : {
    "message" : "Decrease font-size by 1",
    "description" : "Use keyNumpad- to decrease font size"
  },
  "keyNumpadAsterisk" : {
    "message" : "Numpad Asterisk (Multiply)",
    "description" : ""
  },
  "fontReset" : {
    "message" : "Reset font-size",
    "description" : "Reset font size to original"
  },
  "mouseLeftClick" : {
    "message" : "left-click on mouse",
    "description" : "left mouse click"
  },
  "keyAlt" : {
    "message" : "Alt",
    "description" : "Alt-key used with mouse-click"
  },
  "removeOpposite" : {
    "message" : "Remove everything but highlighted box",
    "description" : "Remove opposite of highlight"
  },
  "keyShift" : {
    "message" : "Shift",
    "description" : "Shift-key used with mouse-click"
  },
  "fullWidth" : {
    "message" : "Set box width to 100% &amp; margins to zero (highlight turns blue)",
    "description" : "Make highlighted element full width & add blue outline"
  },
  "keyF1" : {
    "message" : "F1",
    "description" : "F1 key name"
  },
  "keyF1Title" : {
    "message" : "Function One",
    "description" : "F1 key used to toggle messages"
  },
  "toggleMessages" : {
    "message" : "Toggle action messages",
    "description" : "Action message display is toggled by the F1 key"
  },
  "keyPS" : {
    "message" : "PrtScn",
    "description" : "Print Screen key (abbreviation)"
  },
  "keyPSTitle" : {
    "message" : "Print Screen",
    "description" : "Print Screen key full name added to title"
  },
  "printPage" : {
    "message" : "Print Page",
    "description" : "Print the current page"
  },
  "keyEsc" : {
    "message" : "Esc",
    "description" : "Escape key to close Printliminator"
  },
  "keyEscTitle" : {
    "message" : "Escape",
    "description" : "Escape key full name"
  },
  "abort" : {
    "message" : "Disable Printliminator, but save undo history",
    "description" : "Disable Printliminator, but save undo history."
  }
}
```