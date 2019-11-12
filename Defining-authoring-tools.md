## Definitions

From normative ATAG glossary:

> Any web-based or non-web-based application(s) that can be used by authors (alone or collaboratively) to create or modify web content for use by other people (other authors or end users).  

[Mike Gifford](https://openconcept.ca/blog/mike/web-accessibility-complicated-atag-necessary):

> Web accessibility is complicated. Building a CMS that supports solid accessibility defaults is more complicated. Creating an authoring environment that makes it easier to create accessible content for authors is even more difficult still. This is the challenge that ATAG presents to those who are making web authoring environments. 

Examples, according to normative glossary:

* WYSWIYG editors
  - [TinyMCE accessibility](https://www.tiny.cloud/docs/advanced/accessibility/), [email: v3 used to be ATAG 2 compliant](https://lists.w3.org/Archives/Public/w3c-wai-ig/2017JulSep/0195.html)
  - CKEditor ([IBM leads ATAG/WCAG for CKEditor](https://docs.google.com/presentation/d/1wcJlkKoBPX_-c_srSO0c6dm48YUZngAe8iujqxmb0Cg/pub?start=false&loop=false&delayms=3000#slide=id.g370ddbc0a_064))
* software that edits source code
* “Save as HTML” features
* CMSes
* tools to create online courses
* form generators
* GitHub wikis

Other ways to phrase it

* a tool that _multiplies_ the effect of accessibility

Other examples we could consider:

* components in frameworks
* static site generators
* AMP (?)

## Examples

### Websites that make websites

* Wix 
* Wordpress.com
* Squarespace
* Godaddy website builder
* Medium
* dev.to
* GitHub wiki builder
* [Weebly](https://www.weebly.com/)
* [Webflow](https://www.webflow.com)
* [Sitemanager](https://www.sitemanager.io/)

### WYSIWYG 

* [Draft.js](https://draftjs.org/) from Facebook (used both by Twitter and Facebook for content creation)

### Social Media 

* Twitter
	* Note: “draft tweet” uses [Draft.js](https://twitter.com/necolas/status/1156578889797427201)
* Buffer

### Education: course builders / e-learning

* [Coursera](https://coursera.org)
* [Udacity](https://udacity.com)
* [Udemy](https://www.udemy.com/)
* [Khan Academy](https://www.udemy.com/)
* [Everfi](https://everfi.com/)

### Other

* [gd2md-html](https://github.com/evbacher/gd2md-html/wiki) (Google Docs to HTML)

## Beyond ATAG 2

### Pattern libraries

Pattern libraries (often seen in design systems, also called front-end style guides) are collections of reusable patterns (bits of HTML, CSS and JS). Organisations large and small use them so that their team(s) can quickly put together websites without reinventing the wheel.

If a CMS has a multiplier effect, maybe pattern libraries do too.

Examples of pattern libraries that mention accessibility or having it “built-in”:

* [BBC Gel](https://bbc.github.io/gel/) (“Guidance for developers building accessible websites based on BBC GEL.”)
* [Sainsbury's](https://luna.sainsburys.co.uk/accessibility)
* [Australian government](https://designsystem.gov.au/)
* [Deque Cauldron](https://pattern-library.dequelabs.com/)
* [Starbucks](https://www.starbucks.com/developer/pattern-library) - [dev on Twitter](https://twitter.com/davidbrunelle/status/1089636184379219968): “Case in point: Our pattern library exposes buttons and form fields as reusable components. It requires *effort* to make an implementation inaccessible.” 

### Websites that aren't authored: the “templates + data” paradigm

An increasing amount of websites have their full markup generated in JavaScript. Markup is defined in templates, combined with data and generated into a page either on the fly or on the server.

This means the page does not get _authored_ in the traditional sense, the content and markup are separated differently. Content comes from APIs and/or static files, markup comes from templates.

Some CMSes, like [Netlify CMS](https://www.netlifycms.org/) and [Contentful](https://www.contentful.com/) let users edit this data by supplying content fields for exactly the data that is required, rather than a WYSIWYG editor.  

### Block editors

Block editors don't just let content editors write a long blurb of text, they let them create blocks that go into specific templates, and that can often be reordered with drag and drop.

It's templates that can be reused by content editors without HTML knowledge.

* WordPress: Gutenberg, also: [ACF | Advanced Custom Fields Plugin](https://www.advancedcustomfields.com/)
* Drupal: Layout Builder (see: [Why Drupal's Layout Builder is so powerful and unique | Dries Buytaert](https://dri.es/why-drupal-layout-builder-is-so-unique-and-powerful))

Note, [Gutenberg blocks are CMS agnostic](https://gutenbergcloud.org/) and [Gutenberg for Drupal](https://www.drupal.org/project/gutenberg) also exists.

* [The State Of Advanced Website Builders](https://www.smashingmagazine.com/2017/06/advanced-website-builders/)
* [Low-code and no-code tools continue to drive the web forward | Dries Buytaert](https://dri.es/low-code-and-no-code-tools-continue-to-drive-the-web-forward)

#### A bit about why

> [content authors] can be sure that once they have entered the price, description, and uploaded an image of the item, it will look good to the end user and similar to all other gift baskets on the site

(in  [Why Drupal's Layout Builder is so powerful and unique | Dries Buytaert](https://dri.es/why-drupal-layout-builder-is-so-unique-and-powerful))

### AMP
* [ampproject/wg-ui-and-a11y](https://github.com/ampproject/wg-ui-and-a11y): working group that is “Responsible for AMP's visual components & interactions and AMP's overall accessibility and user experience (including published guidelines for AMP UX)”
* [meta-ac/2019-07-01.md at master · ampproject/meta-ac](https://github.com/ampproject/meta-ac/blob/master/meetings/2019-07-01.md#accessibility-discussion), [accessibility issues discussed at F2F](https://github.com/ampproject/meta-ac/blob/master/meetings/2019-03-f2f.md#accessibility)
* [Ethan Marcotte on AMP carousels in screenreaders](https://ethanmarcotte.com/wrote/amphora/)

