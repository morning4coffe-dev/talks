# Try these on your own editor

Every line below broke a real rich text editor, or came close. They take about ten minutes together.

## Typing

1. Press Ctrl+B with nothing selected and type. The new letters are bold.
2. Press Ctrl+B again, move the caret away and back, and type. Is it still bold? In RichEdit it isn't.
3. Select text that starts bold and ends plain, and type x. In RichEdit the x is bold, because it takes the format of the first character.
4. Type ż on a Polish layout (AltGr+Z), @ on a Czech one (AltGr+V) and « on Canadian Multilingual (AltGr+Z). You should get the character, and no shortcut should run.
5. Type one word with a Japanese, Chinese or Korean input method and press Ctrl+Z once. The whole word should go.

## Undo

6. Change the text from your own change handler while an undo is running, then press redo. Nothing should come back in the wrong place.
7. Make the box read-only and press Ctrl+Z. In WinUI nothing happens.

## Two copies of the text

8. Write two paragraphs with bold in the second. On a phone, add one character to the first. Is the bold still there?
9. Make half of an emoji bold through your API. It may look odd, but it shouldn't crash.

## Files and links

10. Paste an http, a mailto, a file and a javascript link. Which of them open without asking?
11. Open a file with 300 nested groups, or one that never closes them. You want an error message, not a hang.

## Everything around the text

12. On a phone, put the caret on the last line of a tall editor and open the keyboard. Can you still see the caret?
13. Turn on a screen reader and ask it which words are bold.
14. Leave the editor alone for ten seconds. Is it still redrawing?

## Where to look when one of them fails

Look at the place where two versions of the same text meet:

- the native input and your document
- an event and the state it changes
- a keyboard layout and your shortcuts
- an offset and a character
- a file format and its parser
