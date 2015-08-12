Trac supports using _re[[StructuredText]]_ (RST) as an alternative to wiki markup in any context [[WikiFormatting]] is used.

From the re[[StucturedText]] webpage:
 "_re[[StructuredText]] is an easy-to-read, what-you-see-is-what-you-get plaintext markup syntax and parser   system. It is useful for in-line program documentation (such as Python docstrings), for quickly creating  simple web pages, and for standalone documents. re[[StructuredText]] is designed for extensibility for  specific application domains. _"

If you want a file from your Subversion repository be displayed as re[[StructuredText]] in Trac's source browser, set `text/x-rst` as value for the Subversion property `svn:mime-type`. See [[trac:source:/trunk/INSTALL | this example]].

h3. Requirements 

Note that to activate RST support in Trac, the python docutils package must be installed. 
If not already available on your operating system, you can download it at the "RST Website":http://docutils.sourceforge.net/rst.html.

Install docutils using `easy_install docutils`. Do not use the package manager of your OS (e.g. `apt-get install python-docutils`), because Trac will not find docutils then.

h3. More information on RST 


* re[[StructuredText]] Website -- http://docutils.sourceforge.net/rst.html
* RST Quick Reference -- http://docutils.sourceforge.net/docs/rst/quickref.html

----

h2. Using RST in Trac 

To specify that a block of text should be parsed using RST, use the _rst_ processor. 

h3. [[TracLinks]] in re[[StructuredText]] 


* Trac provides a custom RST directive `trac::` to allow [[TracLinks]] from within RST text.
   ||= Wiki Markup ||= Display ||
   <pre><code>#!td
     {{{
     {{{
     #!rst
     This is a reference to |a ticket|

     .. |a ticket| trac:: #42
     </code></pre>
     }}}
   }}}
   <pre><code>#!td
     {{{
     #!rst
     This is a reference to |a ticket|

     .. |a ticket| trac:: #42
     </code></pre>
   }}}

* Trac allows an even easier way of creating [[TracLinks]] in RST, using the custom `:trac:` role.
   ||= Wiki Markup ||= Display ||
   <pre><code>#!td
     {{{
     {{{
     #!rst
     This is a reference to ticket `#12`:trac:

     To learn how to use Trac, see `[[TracGuide]]`:trac:
     </code></pre>
     }}}
   }}}
   <pre><code>#!td
     {{{
     #!rst
     This is a reference to ticket `#12`:trac:

     To learn how to use Trac, see `[[TracGuide]]`:trac:
     </code></pre>
   }}}

 For a complete example of all uses of the `:trac:` role, please see [[WikiRestructuredTextLinks]]. 


h3. Syntax highlighting in re[[StructuredText]] 


There is a directive for doing [[TracSyntaxColoring]] in RST as well. The directive is called
code-block

||= Wiki Markup ||= Display ||
<pre><code>#!td
  {{{
  {{{
  #!rst

  .. code-block:: python

     class Test:

         def [[TestFunction]](self):
             pass
  
  </code></pre>
  }}}
}}}
<pre><code>#!td
  {{{
  #!rst

  .. code-block:: python

     class Test:

         def [[TestFunction]](self):
             pass

  </code></pre>
}}}
Note the need to indent the code at least one character after the `.. code-block` directive.

h3. Wiki Macros in re[[StructuredText]] 


For doing [[[[WikiMacros]] | Wiki Macros]] in RST you use the same directive as for syntax highlighting i.e code-block.

||= Wiki Markup ||= Display ||
<pre><code>#!td
  {{{
  {{{
  #!rst

  .. code-block:: [[RecentChanges]]

     Trac,3

  </code></pre>
  }}}
}}}
<pre><code>#!td
  {{{
  #!rst

  .. code-block:: [[RecentChanges]]

     Trac,3

  </code></pre>
}}}

Or a more concise Wiki Macro like syntax is also available, using the `:code-block:` role:

||= Wiki Markup ||= Display ||
<pre><code>#!td
  {{{
  {{{
  #!rst

  :code-block:`[[RecentChanges]]:Trac,3`
  </code></pre>
  }}}
}}}
<pre><code>#!td
  {{{
  #!rst

  :code-block:`[[RecentChanges]]:Trac,3`
  </code></pre>
}}}

h3. Bigger RST Example 

The example below should be mostly self-explanatory:

||= Wiki Markup ||= Display ||
<pre><code>#!td
{{{
#!html
<pre class="wiki">{{{
#!rst
[[FooBar]] Header
=============
re[[StructuredText]] is **nice**. It has its own webpage_.

A table:

=h4.  ===h2.   

   Inputs     Output
------------  ------
  A      B    A or B
=h4.  ===h2.   

False  False  False
True   False  True
False  True   True
True   True   True
=h4.  ===h2.   


RST [[TracLinks]]
-------------

See also ticket `#42`:trac:.

.. _webpage: http://docutils.sourceforge.net/rst.html
</code></pre></pre>
}}}
}}}
<pre><code>#!td
{{{
#!rst
[[FooBar]] Header
=============
re[[StructuredText]] is **nice**. It has its own webpage_.

A table:

=h4.  ===h2.   

   Inputs     Output
------------  ------
  A      B    A or B
=h4.  ===h2.   

False  False  False
True   False  True
False  True   True
True   True   True
=h4.  ===h2.   


RST [[TracLinks]]
-------------

See also ticket `#42`:trac:.

.. _webpage: http://docutils.sourceforge.net/rst.html
</code></pre>
}}}

----
See also: [[WikiRestructuredTextLinks]], [[WikiProcessors]], [[WikiFormatting]]
