# Emoji shortcodes at the start of a wrapped line

As of 2026-12-23, GitHub does not render an emoji shortcode such as `:ab:` when it starts a line that continues a
paragraph after a soft line break. Every other shortcode in the same run of plain text then fails too. What decides it
is the first `:word:` in the run, whether or not it is a real emoji: if that one starts a wrapped line, nothing in the
run renders (examples 3 to 7). This happens in Markdown files; comments, where a soft line break becomes `<br>`, render
every example below.

cmark-gfm parses each example into the same tree as a working one: the shortcode is plain text in a text node after
a `softbreak` node. The failure is in the emoji step that runs after parsing, and probably on the HTML: the run of
text that renders or fails together ends where an HTML text node would. In example 9, bold text at the end of the
previous line ends the text node, and the next line renders, although cmark-gfm gives that line the same node as in
example 3. A `<br>` in comments ends it the same way.

Each example shows the source in a `<pre>` block, then the same source rendered.

## 1. At the start of a paragraph: renders.

<pre>
:ab: starts this paragraph, and :ab: is later on the same line.
</pre>

:ab: starts this paragraph, and :ab: is later on the same line.

## 2. Mid-line, after a soft line break: renders.

<pre>
This paragraph wraps here,
and :ab: is in the middle of the second line.
</pre>

This paragraph wraps here,
and :ab: is in the middle of the second line.

## 3. At the start of a line after a soft line break: does not render, and neither does the later one on the same line.

<pre>
This paragraph wraps here,
:ab: starts the second line, and :ab: is later on it.
</pre>

This paragraph wraps here,
:ab: starts the second line, and :ab: is later on it.

## 4. As above, with another line after it: the shortcode on the later line does not render either.

<pre>
This paragraph wraps here,
:ab: starts the second line,
and :ab: is in the middle of the third.
</pre>

This paragraph wraps here,
:ab: starts the second line,
and :ab: is in the middle of the third.

## 5. As above, but with a shortcode on an earlier line: every shortcode renders, including the one at the start of a line.

<pre>
This paragraph has :ab: on its first line,
:ab: starts the second line,
and :ab: is in the middle of the third.
</pre>

This paragraph has :ab: on its first line,
:ab: starts the second line,
and :ab: is in the middle of the third.

## 6. As above, but what comes earlier is shaped like a shortcode and is not one: the shortcode at the start of a line still renders.

<pre>
This paragraph has :notanemoji: on its first line,
:ab: starts the second line, and :ab: is later on it.
</pre>

This paragraph has :notanemoji: on its first line,
:ab: starts the second line, and :ab: is later on it.

## 7. A line starting with something that looks like a shortcode but is not one: the real shortcode after it does not render.

<pre>
This paragraph wraps here,
:notanemoji: starts the second line, and :ab: is later on it.
</pre>

This paragraph wraps here,
:notanemoji: starts the second line, and :ab: is later on it.

## 8. A line starting with a colon that does not form a shortcode: renders.

<pre>
This paragraph wraps here,
: a lone colon starts the second line, and :ab: is later on it.
</pre>

This paragraph wraps here,
: a lone colon starts the second line, and :ab: is later on it.

## 9. The previous line ends in bold text: renders.

<pre>
This paragraph wraps after **bold text**
:ab: starts the second line, and :ab: is later on it.
</pre>

This paragraph wraps after **bold text**
:ab: starts the second line, and :ab: is later on it.

## 10. After a hard line break (a trailing backslash): renders.

<pre>
This paragraph breaks here,\
:ab: starts the second line, and :ab: is later on it.
</pre>

This paragraph breaks here,\
:ab: starts the second line, and :ab: is later on it.
