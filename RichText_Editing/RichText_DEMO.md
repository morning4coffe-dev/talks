# A Text Box Is Never Just a Text Box: Rich Editing - DEMOs

One app, one RichEditBox, nine pages. It runs in your browser:

https://morning4coffe-dev.github.io/uno-rich-edit-sample/

Click a name at the bottom to open a page, or press F1 to F9. F10 starts the page again, F11 hides or shows what the editor knows.

## It's just a text box (F1)

1. Type Hello, select it, press Ctrl+B

## Keyboards (F2)

1. Polish: AltGr+Z types ż

2. Czech on a Mac: the hook, then d, types ď

3. Japanese: type nihongo, press Space, get 日本語, then undo the whole word with one Ctrl+Z

## Where does bold live when there is no text? (F3)

1. Type a word and a space, press Ctrl+B, type again: bold

2. F10, a word and a space, Ctrl+B, left arrow, right arrow, type again: plain

## Is the x bold? (F4)

1. Everything is selected. Type x: it takes the format of the first character it replaces

## An emoji is two halves (F5)

1. Only one half is bold. It used to crash the layout

## Undo plus one event handler (F6)

1. Type d, press Ctrl+Z: a handler inserts x while undo is running

2. Press Ctrl+Y: nothing to redo, and the text stays xabc

## Links (F7)

1. Click into the mailto link and press Enter: it asks first, and the default button is Cancel

## Math (F8)

1. One MathML equation, and the brackets grow with it

## RTF test pack (F9)

1. Page Down and Page Up step through fifteen small files, one edge case each

2. The same files in Word, WordPad or LibreOffice look different

## The hidden textarea (browser only)

1. Press "Hidden input" at the bottom right and type: the browser gets the text and the selection, never the bold

## Useful links

[RichText_AdditionalLinks.md]
