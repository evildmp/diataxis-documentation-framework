Help translate Diátaxis
=======================

If you'd like to help translate Diátaxis into your language, that would be very welcome. `Join us on Slack <https://join.slack.com/t/diataxis/shared_invite/zt-4abrs3ykn-ysfaJP2SZhd8Ff5PxGufdg>`_ if you'd like to contribute.

How translation works
---------------------

The Diátaxis website is built using Sphinx, and the contents are written in `reStructuredText <https://en.wikipedia.org/wiki/ReStructuredText>`_ (a simple markup language designed for documentation).

The source code is on GitHub, and `the page contents are in the source directory <https://github.com/evildmp/diataxis-documentation-framework/tree/main/source>`_.

Sphinx builds pages from the source, and turns each page into a series of translatable strings. When I make any changes to the original text, I push the new strings to Transifex, which is where translators do their work.

This is what it looks like to a translator in Transifex (Transifex calls pages "resources"):

..  image:: /images/transifex-interface.png
    :alt: Translating a fragment of the index page into Chinese

When I get notified about new translations, I pull them into down and check them, then add them to the Diátaxis repository in ``.po`` files. The string in the image above is in `the index.po file for Chinese <https://github.com/evildmp/diataxis-documentation-framework/blob/main/translation/zh_CN/LC_MESSAGES/index.po#L79-L81>`_ (if line numbers haven't changed, that will be the exact place in the file).

When the site is built on Read the Docs, it uses the ``.po`` files to build the translated versions alongside the English original.

Staging and development
-----------------------

Translations won't always get on to the Diátaxis site straight away. In fact there are three versions of it:

* `diataxis.fr <https://diataxis.fr>`_, the final published site, based on the Git ``release`` branch
* `diataxis-staging.readthedocs.io <https://diataxis-staging.readthedocs.io>`_, the version that will become the published version, based on the Git ``staging`` branch. It contains only the languages that are ready for publication.
* `diataxis-development.readthedocs.io <https://diataxis-development.readthedocs.io>`_, work in progress, based on the Git ``main`` branch. It contains all translation work so far.

New changes start in ``main``, go through ``staging`` and are finally merged to ``release``.


Working on Transifex
---------------------

You will need an account on `Transifex <https://transifex.com>`_.

When working on Transifex you will need to get used working on translations one string at a time. It's not perfect, because it makes it harder to see the work in context, but it's necessary for the workflow.

References and file names
~~~~~~~~~~~~~~~~~~~~~~~~~

Don't translate names of files or Sphinx references. For example, if you see the string ``:doc:`tutorials` - learning-oriented experiences`` you need to leave ``tutorials`` as it is.

Right now page URLs are *not* being translated, so the French page for *Tutoriels* will be at https://diataxis-translated.readthedocs.io/fr/tutorials/.

That's not very elegant, but at this stage I don't know if there is an alternative.


Placeholders
~~~~~~~~~~~~

In Transifex you will sometimes see `numbered placeholder symbols <https://help.transifex.com/en/articles/6240403-translating-html-content>`_ for functional Sphinx references. Your translation should include the placeholders too.

I recommend turning on "Raw editor mode" in the *Transifex Editor Preferences*. This shows the actual raw text, instead of obscuring it with placeholders.


Joining a language team
~~~~~~~~~~~~~~~~~~~~~~~

Go to the `Diátaxis page on Transifex <https://explore.transifex.com/danieleprocida/diataxis/>`_, and select `Join this project <https://app.transifex.com/join/?o=danieleprocida&p=diataxis&t=opensource>`_.

There you'll find the option to join the translation team for the language you're interested in. After that I will receive notification of your join request, and will add you to the team. Your own `Transifex dashboard <https://app.transifex.com/home/>`_ will remain blank until I do.

Email me to let me know, or better send me a message in the `Slack group <https://join.slack.com/t/diataxis/shared_invite/zt-4abrs3ykn-ysfaJP2SZhd8Ff5PxGufdg>`_. The Transifex notifications don't come in immediately.

Once you've been added to the team, you'll see an overview of the available languages. You can see all of them, but can only translate the one whose team you're in.

How translators should work
---------------------------

The aim in this project is to produce the highest-quality translations of Diátaxis. A lot of care and effort has gone into formulating its thoughts and ideas, and it deserves the same in other languages.

Using AI
~~~~~~~~

**Do not** simply put the Diátaxis text into an LLM and contribute the results to this project. That is not helpful or wanted. If it looks like translation contributions are just machine-generated, they will be rejected.

The reason is that they are simply not good enough, and working that way actively presents a translator from engaging with the challenge of rendering the thoughts and ideas into another language.

*It doesn't mean you shouldn't use AI.* I have used it extensively, to challenge the translations I've made, check for consistency, consider other ways of expressing the same idea and so on. It has been especially useful at pointing out the bigger picture of context when I am focused on a particular string, for example noting how I have chosen to translate the same thoughts in other places.

Where to start
~~~~~~~~~~~~~~

**The first page to translate** (Transifex calls pages "resources") for a new language should always be *Start here*. It should also be the first one to refer to if you're contributing to an existing language.

The reason for that is that it covers the whole of Diátaxis in one page, and gathers together almost all the special terms and forms of words that you will encounter elsewhere. It should be a good guide to translation decisions in general.


Improving and correcting other translators' work
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Translators are very polite, and hesitant to change the translations others have made. However, it really is fine to do that as long as it is done respectfully.

If you see something that you can improve, mention your intentions in  `the Slack group <https://join.slack.com/t/diataxis/shared_invite/zt-4abrs3ykn-ysfaJP2SZhd8Ff5PxGufdg>`_.

What to aim for
~~~~~~~~~~~~~~~

I prefer translations to contain good translations for key terms **in their own language**. Even if it has become common to use the English term "how-to" in your language, I don't want the translations to do that. Translations should use a native alternative, consistently.

I care much more about **the meaning and force of the ideas** in Diátaxis than the preservation of the way I have expressed them in English. I certainly don't want or expect literal translation. Translations should be idiomatic and sound unforced. Use native sentence structures and constructions. If better metaphors or turns of phrase exist in your language, use those. I'll be happy to discuss those questions.


Be aware of context
~~~~~~~~~~~~~~~~~~~

**Take note of the bigger picture.** When you're looking at string by string translations, it's easy to acquire tunnel vision and lose awareness of the context.


Correcting and updating others' translations
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

I expect that translation will be collaborative work involving multiple translators, not all of whom might agree on how to translate a particular string.

If you see something that's clearly wrong (spelling, grammar, punctuation, lost meaning, unidiomatic rendering) correct it.

If it's more complex, and seems like a stylistic choice or a question of judgement, it would be good to discuss it first on `the Slack group <https://join.slack.com/t/diataxis/shared_invite/zt-4abrs3ykn-ysfaJP2SZhd8Ff5PxGufdg>`_.


Conventions
----------------

Gender of *Diátaxis*
~~~~~~~~~~~~~~~~~~~~

In European languages, *Diátaxis* is feminine. This follows the pattern for words like *praxis*, *thesis* and so on.


Notes for Italian translators
-----------------------------

The form of address in Diátaxis is *voi*.

..  spelling:word-list::

    Applicare

Page titles and headings may use the infinitive (e.g. "Applicare Diátaxis") where appropriate.

-------

Translation contributions are accepted under the `Creative Commons Attribution-ShareAlike 4.0 International Public License <https://github.com/evildmp/diataxis-documentation-framework/blob/main/LICENSE.rst>`_.
