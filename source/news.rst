News & Updates
==============

..  news-item:: New Chinese translation
    :date: 2026-12-20

    `Yufei Li <https://yufeiminds.com>`_ has done a huge amount of work to produce a Chinese translation, and it's finally available.

    In doing so, he also had to create a new Sphinx extension to handle spaces in Chinese/Japanese/Korean Sphinx markup: `GitHub <https://github.com/yufeiminds/sphinx-cjk-aware>`_.

    The problem is that for inline markup such as ``*`` (for emphasis) to work in Sphinx, it must be surrounded by a recognised delimiter (whitespace or punctuation). That's not how Chinese and Japanese work; they should not have spaces around the characters.

    For example, ``即它 <em>为什么</em> 有效`` is not correct.

    sphinx-cjk-aware allows the author to write ``即它 *为什么* 有效`` and produces the correct output: ``即它<em>为什么</em>有效``.

    * `sphinx-cjk-aware on PyPI <https://pypi.org/project/sphinx-cjk-aware/>`_
    * `sphinx-cjk-aware documentation <https://yufeiminds.github.io/sphinx-cjk-aware/index.html>`_

    Thank you for the magnificent work!

..  news-item:: Content updates
    :date: 2026-12-20

    I have done a lot of work on wording used in multiple places (starting with diagrams) to tighten up the expression of key ideas.

    The :doc:`foundations` page has been almost completely rewritten.

..  news-item:: Multiple site improvements
    :date: 2026-12-20

    **Better diagrams** - previously, the diagrams used in the site were images. That wasn't particularly accessible, and was awkward for translated versions (they just used the English diagrams).

    Now the diagrams are pure HTML/CSS, and can be translated. See :doc:`foundations` for some examples.

    Diagrams are generated programmatically by a new Sphinx extension.

    **Dark mode** has been improved.

..  news-item:: New atom feed
    :date: 2026-08-06

    Added an atom feed, https://diataxis.fr/atom.xml.

..  news-item:: Polish translation
    :date: 2026-08-04

    `Diátaxis is now available in Polish <https://diataxis.fr/pl>`_, courtesy of the translation efforts of `Piotr Nawrot <https://piotrnawrot.com/>`_.

    Other translations are in progress.

    :doc:`More information about translating Diátaxis <translation>`
