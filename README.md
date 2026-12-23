# Emoji shortcodes at the start of a wrapped line

As of 2026-12-23, GitHub does not render an emoji shortcode such as `:ab:` when it starts a line that continues a paragraph after a soft
line break. Other shortcodes later in the same paragraph then fail too, unless an earlier line in the paragraph has
one. This happens in Markdown files; comments, where a soft line break becomes `<br>`, render every example below.

cmark-gfm parses each example into the same tree as a working one: the shortcode is plain text in a text node after
a `softbreak` node. The failure is in the emoji step that runs after parsing.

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

## 6. A line starting with something that looks like a shortcode but is not one: the real shortcode after it does not render.

<pre>
This paragraph wraps here,
:notanemoji: starts the second line, and :ab: is later on it.
</pre>

This paragraph wraps here,
:notanemoji: starts the second line, and :ab: is later on it.

## 7. A line starting with a colon that does not form a shortcode: renders.

<pre>
This paragraph wraps here,
: a lone colon starts the second line, and :ab: is later on it.
</pre>

This paragraph wraps here,
: a lone colon starts the second line, and :ab: is later on it.

## 8. After a hard line break (a trailing backslash): renders.

<pre>
This paragraph breaks here,\
:ab: starts the second line, and :ab: is later on it.
</pre>

This paragraph breaks here,\
:ab: starts the second line, and :ab: is later on it.
