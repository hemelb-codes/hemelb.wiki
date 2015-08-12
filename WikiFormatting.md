[[[[TracGuideToc]]]]

Wiki markup is a core feature in Trac, tightly integrating all the other parts of Trac into a flexible and powerful whole.

Trac has a built in small and powerful wiki rendering engine. This wiki engine implements an ever growing subset of the commands from other popular Wikis,
especially "MoinMoin":http://moinmo.in/ and [trac:[[WikiCreole]]].


This page will give you an in-depth explanation of the wiki markup available anywhere [[WikiFormatting]] is allowed.

The _Cheat sheet'' below gives you a quick overview for the most common syntax, each link in the ''Category_ column will lead you to the more detailed explanation later in this page.

A few other wiki pages present the advanced features of the Trac wiki markup in more depth: 
 - [[TracLinks]] covers all the possible ways to refer precisely to any Trac resource or parts thereof,
 - [[WikiPageNames]] talks about the various names a wiki page can take, [[CamelCase]] or not
 - [[WikiMacros]] lists the macros available for generating dynamic content,
 - [[WikiProcessors]] and [[WikiHtml]] details how parts of the wiki text can be processed in special ways


h2. Cheat sheet 


||||||||
|-----------------------------------------------------------
<pre><code>#!th rowspan=3
[[#[[FontStyles]] | Font Styles]]
</code></pre>
|| `*bold_'`, `''italic''`, `'''''Wikipedia style_*` || \
|| *bold_', ''italic'', '''''Wikipedia style_* ||
|| <code>`monospaced and _nowiki_`</code> || \
|| `monospaced and _nowiki_` ||
|| `**bold**`, `//italic//`, `**//WikiCreole style//**` || \
|| **bold**, //italic//, **//WikiCreole style//** ||
|-----------------------------------------------------------
||||\
<pre><code>#!td 
 {{{
 h2. Level 2 

 === Level 3 ^([[#hn | note]])^
 </code></pre>
}}}
<pre><code>#!td style="padding-left: 2em"
h2. Level 2 

=== Level 3 ^([[#hn | note]])^
</code></pre>
|-----------------------------------------------------------
||||\
<pre><code>#!td
 {{{
 First paragraph
 on multiple lines.

 Second paragraph.
 </code></pre>
}}}
<pre><code>#!td
First paragraph
on multiple lines.

Second paragraph.
</code></pre>
|-----------------------------------------------------------
||||\
<pre><code>#!td
 {{{
* bullets list
   on multiple lines
   1. nested list
     a. different numbering 
        styles
 </code></pre>
}}}
<pre><code>#!td
* bullets list
  on multiple lines
  1. nested list
    a. different numbering
       styles
</code></pre>
|-----------------------------------------------------------
<pre><code>#!th
[[#[[DefinitionLists]] | Definition Lists]]
</code></pre>
<pre><code>#!td
 {{{
  term:: definition on
         multiple lines
 </code></pre>
}}}
<pre><code>#!td
 term:: definition on
        multiple lines
</code></pre>
|-----------------------------------------------------------
||||\
<pre><code>#!td
 {{{
 {{{
 multiple lines, _no wiki_
       white space respected
 </code></pre>
 }}}
}}}
<pre><code>#!td
 {{{
 multiple lines, _no wiki_
       white space respected
 </code></pre>
}}}
|-----------------------------------------------------------
||||\
<pre><code>#!td
 {{{
   if there's some leading
   space the text is quoted
 </code></pre>
}}}
<pre><code>#!td
 if there's some leading
 space the text is quoted
</code></pre>
|-----------------------------------------------------------
||||\
<pre><code>#!td
 {{{
 >> ... (I said)
 > (he replied)
 </code></pre>
}}}
<pre><code>#!td
>>... (I said)
> (he replied)
</code></pre>
|-----------------------------------------------------------
||||\
<pre><code>#!td
 {{{
 |||| Cell ||
 ||||  (details below)  ||
 </code></pre>
}}}
<pre><code>#!td
|||| Cell ||
||||  (details below)  ||
</code></pre>
|-----------------------------------------------------------
<pre><code>#!th rowspan=2
[[#Links | Links]]
</code></pre>
|| `http://trac.edgewall.org` ||\
|| http://trac.edgewall.org ||
|| `[[WikiFormatting]] ([[CamelCase]])` ||\
|| [[WikiFormatting]] ([[CamelCase]]) ||
|-----------------------------------------------------------
<pre><code>#!th rowspan=5
[[#[[TracLinks]] | [[TracLinks]]]]
</code></pre>
|| `wiki:[[WikiFormatting]]`, `wiki:"WikiFormatting"` ||\
|| wiki:[[WikiFormatting]], wiki:"WikiFormatting" ||
|| `#1 (ticket)`, `[1] (changeset)`, `{1} (report)` ||\
|| #1 (ticket), [1] (changeset), {1} (report) ||
|| `ticket:1, ticket:1#comment:1` ||\
|| ticket:1, ticket:1#comment:1 ||
|| `Ticket [[ticket:1]`, | `[ticket:1 ticket one]]` ||\
|| Ticket [[ticket:1], | [ticket:1 ticket one]] ||
|| `Ticket [[[ticket:1]]`, | `[[ticket:1|ticket one]]]` ||\
|| Ticket [[[ticket:1]], | [[ticket:1|ticket one]]] ||
|-----------------------------------------------------------
<pre><code>#!th rowspan=2 
[[#[[SettingAnchors]] | Setting Anchors]]
</code></pre>
|| `[[=#point1 | (1)]] First...` ||\
|| [[=#point1 | (1)]] First... ||
|| `see [[#point1 | (1)]]` ||\
|| see [[#point1 | (1)]] ||
|-----------------------------------------------------------
<pre><code>#!th rowspan=3
[[#Escaping | Escaping Markup]]
</code></pre>
|| `!'' doubled quotes` ||\
|| !'' doubled quotes ||
|| `!wiki:[[WikiFormatting]]`, `WikiFormatting` ||\
|| !wiki:[[WikiFormatting]], WikiFormatting ||
|| `<code>-</code> curly brackets` ||\
|| <code>-</code> curly brackets ||
|-----------------------------------------------------------
|||| `[[[Image(`_link_`)]]` | || [[Image(htdocs:../common/trac_logo_mini.png)]]] ||
|-----------------------------------------------------------
<pre><code>#!th rowspan=2
[[#Macros | Macros]]
</code></pre>
|| `[[[[MacroList]](*)]]` ||  _(short list of all available macros)_  ||
|| `[[Image?]]` ||  _(help for the Image macro)_  ||
|-----------------------------------------------------------
||||\
<pre><code>#!td
 {{{
 {{{
 #!div style="font-size: 80%"
 Code highlighting:
   {{{#!python
   hello = lambda: "world"
   </code></pre>
 }}}
 }}}
}}}
<pre><code>#!td style="padding-left: 2em"
 {{{
 #!div style="font-size: 80%"
 Code highlighting:
   {{{#!python 
   hello = lambda: "world"
   </code></pre>
 }}}
}}}
|-----------------------------------------------------------
||||\
<pre><code>#!td
 {{{
 {{{#!comment
 Note to Editors: ...
 </code></pre>
 }}}
}}}
<pre><code>#!td style="padding-left: 2em"
 {{{#!comment
 Note to Editors: ...
 </code></pre>
}}}
|-----------------------------------------------------------
||||\
<pre><code>#!td
 {{{
 Line [[br]] break 
 Line \\ break
 ----
 </code></pre>
}}}
<pre><code>#!td style="padding-left: 2em"
Line [[br]] break
Line \\ break
----
</code></pre>


h2. Font Styles 


The Trac wiki supports the following font styles:
||||||
<pre><code>#!td
  {{{
   * *bold*, 
     * triple quotes !* 
     can be bold too if prefixed by ! ''', 
   * _italic_
   * *_bold italic''* or _italic and
     * italic bold * ''
   * __underline__
   * <code>monospace</code> or `monospace`
     (hence `<code>` or {{{`</code> quoting)
   * ~~strike-through~~
   * ^superscript^ 
   * ,,subscript,,
   * **also bold**, //italic as well//, 
     and **_ bold italic **_ //(since 0.12)//
  </code></pre>
}}}
<pre><code>#!td
* *bold*, 
   * triple quotes !* 
   can be bold too if prefixed by ! ''', 
* _italic_
* *_bold italic''* or _italic and
   * italic bold * ''
* __underline__
* <code>monospace</code> or `monospace`
   (hence `<code>` or {{{`</code> quoting)
* ~~strike-through~~
* ^superscript^ 
* ,,subscript,,
* **also bold**, //italic as well//, 
   and **_ bold italic **_ //(since 0.12)//
</code></pre>

Notes:
* `<code>...</code>` and <code>`...`</code> commands not only select a monospace font, but also treat their content as verbatim text, meaning that no further wiki processing is done on this text.
* <code> ! </code> tells wiki parser to not take the following characters as wiki format, so pay attention to put a space after !, e.g. when ending bold.
* all the font styles marks have to be used in opening/closing pairs, 
   and they must nest properly (in particular, an `''` italic can't be paired 
   with a `//` one, and `'''` can't be paired with `**`)


h2. Headings 


You can create heading by starting a line with one up to six _equal_ characters ("=")
followed by a single space and the headline text. 

[=#hn]
The headline text can be followed by the same number of "=" characters, but this is no longer mandatory.

Finally, the heading might optionally be followed by an explicit id. If not, an implicit but nevertheless readable id will be generated.

||||||
<pre><code>#!td
  {{{
  == Subheading
  h3. About _this_ 

  h3. Explicit id 
 #using-explicit-id-in-heading
  == Subheading #sub2
</code></pre>
}}}
<pre><code>#!td style="padding: 1em;"
  {{{
  #!div
  == Subheading
  h3. About _this_ 

  h3. Explicit id 
 #using-explicit-id-in-heading
  == Subheading #sub2
  </code></pre>
}}}

h2. Paragraphs 


A new text paragraph is created whenever two blocks of text are separated by one or more empty lines.

A forced line break can also be inserted, using:
||||||
<pre><code>#!td
  {{{
  Line 1[[BR]]Line 2
  </code></pre>
  <pre><code>
  Paragraph
  one

  Paragraph 
  two
  </code></pre>
}}}
<pre><code>#!td
  Line 1[[BR]]Line 2

  Paragraph 
  one

  Paragraph 
  two
</code></pre>

h2. Lists 


The wiki supports both ordered/numbered and unordered lists.

Example:
||||||
<pre><code>#!td
  {{{
   * Item 1
     * Item 1.1
        * Item 1.1.1   
        * Item 1.1.2
        * Item 1.1.3
     * Item 1.2
   * Item 2
  - items can start at the beginning of a line
    and they can span multiple lines
    - be careful though to continue the line 
    with the appropriate indentation, otherwise
  that will start a new paragraph...
  
   1. Item 1
     a. Item 1.a
     a. Item 1.b
        i. Item 1.b.i
        i. Item 1.b.ii
   1. Item 2
  And numbered lists can also be restarted
  with an explicit number:
   3. Item 3
  </code></pre>
}}}
<pre><code>#!td
* Item 1
   * Item 1.1
      * Item 1.1.1   
      * Item 1.1.2
      * Item 1.1.3
   * Item 1.2
* Item 2
- items can start at the beginning of a line
  and they can span multiple lines
  - be careful though to continue the line 
  with the appropriate indentation, otherwise
that will start a new paragraph...

# Item 1
   a. Item 1.a
   a. Item 1.b
      i. Item 1.b.i
      i. Item 1.b.ii
# Item 2
And numbered lists can also be restarted with an explicit number:
# Item 3
</code></pre>


h2. Definition Lists 


The wiki also supports definition lists.

||||||
<pre><code>#!td
  {{{
   llama::
     some kind of mammal, with hair
   ppython::
     some kind of reptile, without hair
     (can you spot the typo?)
  </code></pre>
}}}
<pre><code>#!td
 llama::
   some kind of mammal, with hair
 ppython::
   some kind of reptile, without hair
   (can you spot the typo?)
</code></pre>

Note that you need a space in front of the defined term.


h2. Preformatted Text 


Block containing preformatted text are suitable for source code snippets, notes and examples. Use three _curly braces_ wrapped around the text to define a block quote. The curly braces need to be on a separate line.
  
||||||
<pre><code>#!td
  {{{
  {{{
  def [[HelloWorld]]():
      print *Hello World*
  </code></pre>
  }}}
}}}
<pre><code>#!td
  {{{
  def [[HelloWorld]]():
      print *Hello World*
  </code></pre>
}}}

Note that this kind of block is also used for selecting lines that should be processed through [[WikiProcessors]].

h2. Blockquotes 


In order to mark a paragraph as blockquote, indent that paragraph with two spaces.

||||||
<pre><code>#!td
{{{
Paragraph
  This text is a quote from someone else.
</code></pre>
}}}
<pre><code>#!td
Paragraph
  This text is a quote from someone else.
</code></pre>

h2. Discussion Citations 


To delineate a citation in an ongoing discussion thread, such as the ticket comment area, e-mail-like citation marks (">", ">>", etc.) may be used.  

||||||
<pre><code>#!td
  {{{
  >> Someone's original text
  > Someone else's reply text
  >  - which can be any kind of Wiki markup
  My reply text
  </code></pre>
}}}
<pre><code>#!td
>> Someone's original text
> Someone else's reply text
>  - which can be any kind of Wiki markup
My reply text
</code></pre>


h2. Tables 

h3. Simple Tables 

Simple tables can be created like this:
||||||
<pre><code>#!td
  {{{
  ||Cell 1||Cell 2||Cell 3||
  ||Cell 4||Cell 5||Cell 6||
  </code></pre>
}}}
<pre><code>#!td style="padding: 2em;"
||Cell 1||Cell 2||Cell 3||
||Cell 4||Cell 5||Cell 6||
</code></pre>

Cell headings can be specified by wrapping the content in a pair of '=' characters.
Note that the '=' characters have to stick to the cell separators, like this:
||||||
<pre><code>#!td
  {{{
  ||        ||||||
  ||||  0.10.5  || 0.10.6dev||
  ||||  0.11.6  || 0.11.7dev||
  </code></pre>
}}}
<pre><code>#!td style="padding: 2em;"
||        ||||||
||||  0.10.5  || 0.10.6dev||
||||  0.11.6  || 0.11.7dev||
</code></pre>

Finally, specifying an empty cell means that the next non empty cell will span the empty cells. For example:
||||||
<pre><code>#!td
  {{{
  || 1 || 2 || 3 ||
  |||| 1-2 || 3 ||
  || 1 |||| 2-3 ||
  |||||| 1-2-3 ||
  </code></pre>
}}}
<pre><code>#!td style="padding: 2em;"
|| 1 || 2 || 3 ||
|||| 1-2 || 3 ||
|| 1 |||| 2-3 ||
|||||| 1-2-3 ||
</code></pre>

Note that if the content of a cell "sticks" to one side of the cell and only one, then the text will be aligned on that side. Example:
||||||
<pre><code>#!td
  {{{
  ||=Text =||||
  ||left align    ||        1.0||
  ||  center      ||        4.5||
  ||      right align||     4.5||
  || default alignment ||   2.5||
  ||default||         2.5||
  ||  default ||      2.5||
  || default ||       2.5||
  </code></pre>
}}}
<pre><code>#!td style="padding: 2em;"
||=Text =||||
||left align    ||        1.0||
||  center      ||        4.5||
||      right align||     4.5||
|| default alignment ||   2.5||
||default||         2.5||
||  default ||      2.5||
|| default ||       2.5||
</code></pre>

If contrary to the example above, the cells in your table contain more text, it might be convenient to spread a table row over multiple lines of markup. The `\` character placed at the end of a line after a cell separator tells Trac to not start a new row for the cells on the next line.

||||
<pre><code>#!td
  {{{
  || this is column 1 "new ticket":http://trac.edgewall.org/newticket || \
  || this is column 2 "the road ahead":http://trac.edgewall.org/roadmap || \
  || that's column 3 and last one ||
  </code></pre>
}}}
|-------------
||||
<pre><code>#!td style="padding: 2em;"
|| this is column 1 "new ticket":http://trac.edgewall.org/newticket || \
|| this is column 2 "the road ahead":http://trac.edgewall.org/roadmap || \
|| that's column 3 and last one ||
</code></pre>

h3. Complex Tables 


If the possibilities offered by the simple "pipe"-based markup for tables described above are not enough for your needs, you can create more elaborated tables by using [[#Processors-example-tables | [[WikiProcessor]] based tables]].


h2. Links 


Hyperlinks are automatically created for [[WikiPageNames]] and URLs. !Wiki[[PageLinks]] can be disabled by prepending an exclamation mark "!" character, such as <code>!Wiki[[PageLink]]</code>.

||||||
<pre><code>#!td
  {{{
  [[TitleIndex]], http://www.edgewall.com/, NotAlink
  </code></pre>
}}}
<pre><code>#!td
[[TitleIndex]], http://www.edgewall.com/, NotAlink
</code></pre>

Links can be given a more descriptive title by writing the link followed by a space and a title and all this inside square brackets. 
If the descriptive title is omitted, then the explicit prefix is discarded, unless the link is an external link. This can be useful for wiki pages not adhering to the [[WikiPageNames]] convention.

||||||
<pre><code>#!td
  {{{
   * "Edgewall Software":http://www.edgewall.com
   * [[wiki:[[TitleIndex]] | Title Index]] 
   * [wiki:[[TitleIndex]]] 
   * [wiki:ISO9000]
  </code></pre>
}}}
<pre><code>#!td
   * "Edgewall Software":http://www.edgewall.com
   * [[wiki:[[TitleIndex]] | Title Index]] 
   * [wiki:[[TitleIndex]]] 
   * [wiki:ISO9000]
</code></pre>

Following the [trac:[[WikiCreole]]] trend, the descriptive title can also be specified by writing the link followed by a pipe ('|') and a title and all this inside //double// square brackets. 

<pre><code>#!td
  {{{
   * ["Software":http://www.edgewall.com|Edgewall]
   * [[[wiki:[[TitleIndex]]|Title | Index]]]
     or even [[[[[TitleIndex]]|Title | Index]]]
   * [[wiki:[[TitleIndex]]]]
     * but not ![[[[TitleIndex]]]]! *
   * [[ISO9000]]
  </code></pre>
}}}
<pre><code>#!td
   * ["Software":http://www.edgewall.com|Edgewall]
   * [[[wiki:[[TitleIndex]]|Title | Index]]]
     or even [[[[[TitleIndex]]|Title | Index]]]
   * [[wiki:[[TitleIndex]]]]
     * but not ![[[[TitleIndex]]]]! *
   * [[ISO9000]]
</code></pre>

*Note*: the [trac:[[WikiCreole]]] style for links is quick to type and
certainly looks familiar as it's the one used on Wikipedia and in many
other wikis. Unfortunately it conflicts with the syntax for [[#Macros | macros]].
So in the rare case when you need to refer to a page which is named after
a macro (typical examples being [[TitleIndex]], [[InterTrac]] and [[InterWiki]]), 
by writing `[[[[TitleIndex]]]]` you will actually call the macro instead of linking
to the page.

h2. Trac Links 


Wiki pages can link directly to other parts of the Trac system. Pages can refer to tickets, reports, changesets, milestones, source files and other Wiki pages using the following notations:

||||||
<pre><code>#!td
  {{{
   * Tickets: #1 or ticket:1
   * Reports: {1} or report:1
   * Changesets: r1, [1] or changeset:1
   * ...
   * targeting other Trac instances, 
     so called [[InterTrac]] links:
     - Tickets: #Trac1 or Trac:ticket:1
     - Changesets: [Trac1] or Trac:changeset:1
  </code></pre>
}}}
<pre><code>#!td
* Tickets: #1 or ticket:1
* Reports: {1} or report:1
* Changesets: r1, [1] or changeset:1
* ... 
* targeting other Trac instances, 
   so called [[InterTrac]] links:
   - Tickets: #Trac1 or Trac:ticket:1
   - Changesets: [Trac1] or Trac:changeset:1
</code></pre>

There are many more flavors of Trac links, see [[TracLinks]] for more in-depth information and a reference for all the default link resolvers.


h2. Setting Anchors 


An anchor, or more correctly speaking, an "anchor name":http://www.w3.org/TR/REC-html40/struct/links.html#h-12.2.1 can be added explicitly at any place in the Wiki page, in order to uniquely identify a position in the document:

<pre><code>
[=#point1]
</code></pre>

This syntax was chosen to match the format for explicitly naming the header id [[#Headings | documented above]]. For example:
<pre><code>
h2. Long title 
 #title
</code></pre>

It's also very close to the syntax for the corresponding link to that anchor:
<pre><code>
[#point1]
</code></pre>

Optionally, a label can be given to the anchor:
<pre><code>
[[[=#point1 | *Point 1*]]]
</code></pre>

||||||
|----------------------------------
<pre><code>#!td
  {{{
  [[#point2 | jump to the second point]]

  ...

  Point2:  [=#point2] Jump here
  </code></pre>
}}}
<pre><code>#!td
  [[#point2 | jump to the second point]]

  ...

  Point2:  [=#point2] Jump here
</code></pre>

For more complex anchors (e.g. when a custom title is wanted), one can use the Span macro, e.g. `[[[span(id=point2, | class=wikianchor, title=Point 2, ^(2)^)]]]`.


h2. Escaping Links, [[WikiPageNames]] and other Markup 
 #Escaping

You may avoid making hyperlinks out of [[TracLinks]] by preceding an expression with a single "!" (exclamation mark).

||||||
<pre><code>#!td
  {{{
   !No[[HyperLink]]
   !#42 is not a link
  </code></pre>
  <pre><code>
Various forms of escaping for list markup:
 `-` escaped minus sign \\
 ``1. escaped number  \\
 <code>*</code> escaped asterisk sign
  </code></pre>
}}}
<pre><code>#!td
 !No[[HyperLink]]
 !#42 is not a link

Various forms of escaping for list markup:
 `-` escaped minus sign \\
 ``1. escaped number  \\
 <code>*</code> escaped asterisk sign
</code></pre>

h2. Images 


Urls ending with `.png`, `.gif` or `.jpg` are no longer automatically interpreted as image links, and converted to `<img>` tags.

You now have to use the ![[[Image]] | macro. The simplest way to include an image is to upload it as attachment to the current page, and put the filename in a macro call like `[[Image(picture.gif)]]]`.

In addition to the current page, it is possible to refer to other resources:
* `[[Image(wiki:[[WikiFormatting]]:picture.gif)]]` (referring to attachment on another page)
* `[[Image(ticket:1:picture.gif)]]` (file attached to a ticket)
* `[[[Image(htdocs:picture.gif)]]` | (referring to a file inside the [[[TracEnvironment]] environment]] `htdocs` directory)
* `[[Image(source:/trunk/trac/htdocs/trac_logo_mini.png)]]` (a file in repository)

||||||
<pre><code>#!td
  {{{
  [[Image(htdocs:../common/trac_logo_mini.png)]]
  </code></pre>
}}}
<pre><code>#!td
[[Image(htdocs:../common/trac_logo_mini.png)]]
</code></pre>

See [[WikiMacros]] for further documentation on the `[[Image()]]` macro, which has several useful options (`title=`, `link=`, etc.)


h2. Macros 


Macros are _custom functions_ to insert dynamic content in a page.

||||||
<pre><code>#!td
  {{{
  [[[[RecentChanges]](Trac,3)]]
  </code></pre>
}}}
<pre><code>#!td style="padding-left: 2em"
[[[[RecentChanges]](Trac,3)]]
</code></pre>

See [[WikiMacros]] for more information, and a list of installed macros.

The detailed help for a specific macro can also be obtained more directly by appending a "?" to the macro name.

||||||
<pre><code>#!td
  {{{
  [[[[MacroList]]?]]
  </code></pre>
}}}
<pre><code>#!td style="padding-left: 2em"
[[[[MacroList]]?]]
</code></pre>


h2. Processors 


Trac supports alternative markup formats using [[WikiProcessors]]. For example, processors are used to write pages in 
[[wiki:[[WikiRestructuredText]] | re[[StructuredText]]] or [wiki:[[WikiHtml]] HTML]]. 

||||||
|--------------------------------------------------------
<pre><code>#!td align="center" colspan=2 style="border: 0px; font-size: 90%"

   [[=#Processors-example-html | Example 1:]] HTML

</code></pre>
|--------------------------------------------------------
<pre><code>#!td style="border: 0px"
  {{{
  {{{
  #!html
  <h1 style="text-align: right; color: blue">
   HTML Test
  </h1>
  </code></pre>
  }}}
}}}
<pre><code>#!td valign="top"  style="border: 0px"

{{{
#!html
<h1 style="text-align: right; color: blue">HTML Test</h1>
</code></pre>

}}}
|--------------------------------------------------------
<pre><code>#!td align="center" colspan=2 style="border: 0px; font-size: 90%"

   [[=#Processors-example-highlight | Example 2:]] Code Highlighting

</code></pre>
|--------------------------------------------------------
<pre><code>#!td style="border: 0px"
  {{{
  {{{
  #!python
  class Test:
  
      def __init__(self):
          print "Hello World"
  if __name__ == '__main__':
     Test()
  </code></pre>
  }}}
}}}
<pre><code>
#!td valign="top"  style="border: 0px"

{{{
#!python
class Test:
    def __init__(self):
        print "Hello World"
if __name__ == '__main__':
   Test()
</code></pre>

}}}
|--------------------------------------------------------
<pre><code>#!td align="center" colspan=2 style="border: 0px; font-size: 90%"

       [[=#Processors-example-tables | Example 3:]] Complex Tables

</code></pre>
|--------------------------------------------------------
<pre><code>#!td style="border: 0px"
  {{{
  {{{#!th rowspan=4 align=justify
  With the `#td` and `#th` processors,
  table cells can contain any content:
  </code></pre>
  |----------------
  <pre><code>#!td
    - lists
    - embedded tables
    - simple multiline content
  </code></pre>
  |----------------
  <pre><code>#!td
  As processors can be easily nested, 
  so can be tables:
    {{{#!th
    Example:
    </code></pre>
    <pre><code>#!td style="background: #eef"
    || must be at the third level now... ||
    </code></pre>
  }}}
  |----------------
  <pre><code>#!td
  Even when you don't have complex markup,
  this form of table cells can be convenient
  to write content on multiple lines.
  </code></pre>
  }}}
}}}
<pre><code>
#!td  valign="top"  style="border: 0px"

  {{{#!th rowspan=4 align=justify
  With the `#td` and `#th` processors,
  table cells can contain any content:
  </code></pre>
  |----------------
  <pre><code>#!td
    - lists
    - embedded tables
    - simple multiline content
  </code></pre>
  |----------------
  <pre><code>#!td
  As processors can be easily nested, 
  so can be tables:
    {{{#!th
    Example:
    </code></pre>
    <pre><code>#!td style="background: #eef"
    || must be at the third level now... ||
    </code></pre>
  }}}
  |----------------
  <pre><code>#!td
  Even when you don't have complex markup,
  this form of table cells can be convenient
  to write content on multiple lines.
  </code></pre>

}}}

See [[WikiProcessors]] for more information.


h2. Comments 


Comments can be added to the plain text. These will not be rendered and will not display in any other format than plain text.

||||||
<pre><code>#!td
  {{{
  Nothing to
  {{{
  #!comment
  Your comment for editors here
  </code></pre>
  see ;-)
  }}}
}}}
<pre><code>#!td
  Nothing to
  {{{
  #!comment
  Your comment for editors here
  </code></pre>
  see ;-)
}}}

h2. Miscellaneous 


An horizontal line can be used to separated different parts of your page:

||||||
<pre><code>#!td
  {{{
  Four or more dashes will be replaced 
  by an horizontal line (<HR>)
  ----
  See?
  </code></pre>
}}}
<pre><code>#!td
Four or more dashes will be replaced
by an horizontal line (<HR>)
----
See?
</code></pre>
|----------------------------------
<pre><code>#!td
  {{{
  "macro" style [[br]] line break
  </code></pre>
}}}
<pre><code>#!td
"macro" style [[br]] line break
</code></pre>
|----------------------------------
<pre><code>#!td
  {{{
  WikiCreole style \\ line\\break
  </code></pre>
}}}
<pre><code>#!td
WikiCreole style \\ line\\break
</code></pre>

