I talked to people from various CMSes about how accessibility works in their organisation and what kind of resources/guidance could help them push accessibility forward.

## WordPress

* Presentation: [Joe Dolson tested WordPress against ATAG](https://accessinghigherground.org/wordpress-atag-compliance/) from Accessing Higher Ground
* Some WordPress a11y problems can be patched with plugins like [WP Accessibility](https://www.joedolson.com/wp-accessibility/) and autotested with Tenon via [Access Monitor](https://www.joedolson.com/access-monitor/)
* Talked to Rian Rietveld (former WordPress accessibility team lead) and Andrea Fercia (currently in WordPress accessibility team)

### Gutenberg

#### General

* [Some Gutenberg Accessibility Clarifications](https://www.joedolson.com/2018/10/some-gutenberg-accessibility-clarifications/). Busts myths
* It's about technical accessibilty, it has to work for people / real users, says core developer Drew Jaynes in [Accessibility in Gutenberg is not a one-more feature - WerdsWords](https://werdswords.com/accessibility-in-gutenberg-is-not-a-one-more-feature/)
* Discussion over whether it should be released: [WordPress Accessibility Team Delivers Sobering Assessment of Gutenberg: “We have to draw a line.” – WordPress Tavern](https://wptavern.com/wordpress-accessibility-team-delivers-sobering-assessment-of-gutenberg-we-have-to-draw-a-line#comment-266980)
* [WordPress, Accessibility, and Gutenberg - Joe Dolson Web Accessibility](https://www.joedolson.com/2018/10/wordpress-accessibility-and-gutenberg/)

#### Backlash

> “I can't stop thinking about the fact that @Wordpress (which “powers 31% of the internet”), is about to ship a massive overhaul of their interface without making sure that it's accessible. Why was a11y not a blocker for every new feature, so nothing inaccessible was ever allowed? How dare they ship a new WordPress that's not fully accessible in every way? Shame on @automattic. Shame on @photomatt. 31% of the web cannot suddenly be made inaccessible. I hope someone is preparing a lawsuit, because in the U.S, this is illegal. a11y problems are a blocker. Just think of the millions of people who's job it is to add content to a WordPress website who will be unable to do their job once this update ships. What will happen to them? Will they be fired? How dare @WordPress
 value their developer's convenience above real people's jobs.” 
— [Jen Simmons](https://twitter.com/jensimmons/status/1052582742452568065)

> ”Hey #WordPress. 
>
> Our accessibility lead @RianRietveld is stepping down because she’s hit wall after wall trying to make WP accessible.
> This is a HUGE red flag. 
> A11y is not a priority with leadership. Their decisions affect our core values.
>
> What are we gonna do about it?”
— [Rachel Cherry](https://twitter.com/bamadesigner/status/1049687216723779586)

> After several years of working on WordPress and accessibility and being part of the accessibility team, I have taken the very difficult decision to leave the WordPress accessibility team. I owe it to the team to explain why I have made this decision and how I hope things can improve for the future.

NC State university cites their commitment to WCAG 2.0 as a reason to recommend disabling Gutenberg and using Classic editor instead: [WordPress 5.0, Gutenberg, and Accessibility – Design & Web Services](https://design.oit.ncsu.edu/2018/10/24/gutenberg-accessibility/#advice)

#### Issues

* “I want to just crawl under my desk and never write again” in: [Gutenberg With A Screen Reader: Initial Thoughts And Reactions](https://www.customerservant.com/gutenberg-screen-reader-initial-thoughts-reactions/)
* [A very informal look at Gutenberg accessibility](https://thatdevgirl.com/blog/a-very-informal-look-at-gutenberg-accessibility): tab sequence not logical, toolbar keeps disappearing, could not get to inspector panel options

#### Great improvements

* [Support Navigation and Edit Mode by youknowriad · Pull Request #16500 · WordPress/gutenberg](https://github.com/WordPress/gutenberg/pull/16500#issuecomment-517219571) - work on edit mode with keyboard

#### Good news

> In fact, Gutenberg incorporates some **very useful accessibility tools** that can aid users in avoiding some accessibility pitfalls, such as poor contrast and improper heading structures. Gutenberg doesn’t prevent these issues; but **it will help authors avoid them**.
— Joe Dolson in [Some Gutenberg Accessibility Clarifications](https://www.joedolson.com/2018/10/some-gutenberg-accessibility-clarifications/)

> Gutenberg brings in a heavy reliance on JavaScript for custom block development. To a JavaScript developer like myself, this is a dream scenario. What’s even better is that structure of a custom block is reminiscent of modern frameworks, which make it instantly recognisable and above all, attractive.
> 
> With a solid Webpack (or alternative) setup, we can be putting together custom blocks with ES6 and JSX. This is a world away from wrestling the jQuery-ridden spaghetti jungle of old and it’s a setup that’s making me want to come back to the WordPress community with arms-wide-open to give it a big hug. Gutenburg is more than a new editor because of this. In my opinion, it’s a movement.
— Andy Bell in [Gutenberg: A JavaScript developer’s perspective - Andy Bell - Medium](https://medium.com/@andybelldesign/gutenberg-a-javascript-developers-perspective-601786ab8be4)

* [What Can Be Learned From The Gutenberg Accessibility Situation? — Smashing Magazine](https://www.smashingmagazine.com/2018/12/gutenberg-accessibility-situation/)


## Drupal

* Accessibility statement: https://www.drupal.org/about/features/accessibility \
  > Drupal 7 is designed to support the development of sites that comply with WCAG 2.0 and ATAG 2.0. The Drupal accessibility community will be involved in adopting best practices in Drupal 8 as they evolve. 
* [Drupal A11y project](https://www.drupal.org/project/accessibility)
* [ATAG 2 compliance review from 2011](https://groups.drupal.org/node/164389)
* [Accessibility pledge that theme designers can use](https://groups.drupal.org/node/66323)
* [Blog post: Drupal: Accessible CMS - WCAG 2.0 and ATAG 2.0 Compliant](https://www.knaddison.com/drupal/drupal-accessible-cms-wcag-2-0-and-atag-2-0-compliant)
* [Accessibility Features](https://www.drupal.org/about/features/accessibility)
* [Accessibility handbook](https://www.drupal.org/node/394094)
* [Drupal voor Gemeenten](http://drupalvoorgemeenten.nl/) is an initiative of over 30 Dutch cities who work together on a Drupal theme that is very suitable for cities

[Mike Gifford in WAI-ig mailing list](https://lists.w3.org/Archives/Public/w3c-wai-ig/2017JulSep/0203.html): 

> We wanted to see that a person with a disability can install, develop, administer, edit, publish and view their site.  In Drupal 8 we’ve improved upon the default accessibility in Drupal 7.  Jumping to HTML5 & adding WAI-ARIA has helped a great deal, as most admin interfaces are considerably more complex than the static pages. Most other CMS’s haven’t really even thought about the accessibility of their admin tools.  

[Mike Gifford comment](https://stackoverflow.com/a/9892300) 

* Blog post: [Governments should pay to fix accessibility issues in Drupal and Open Source projects - Drupal Webform Government Open Source Accessibility](https://www.jrockowitz.com/blog/government-accessibility)
* In [Drupal's commitment to accessibility | Dries Buytaert](https://dri.es/drupal-commitment-to-accessibility):
> Without WCAG 2.0 AA conformance, we won't release a stable version of Layout Builder.
* Reddit: [Hi! I am Mike Gifford & i am Drupal's Accessibility Godfather! AMA! : drupal](https://www.reddit.com/r/drupal/comments/4ziqn1/hi_i_am_mike_gifford_i_am_drupals_accessibility/)


## Joomla 

From their accessibility statement:

> Joomla! should be an accessible tool and provide a solid out of the box base for building accessible websites.
>
> Since the birth of Joomla, we have made efforts to make our software meet accessibility requirements.
> With Joomla! 4.0, our next milestone, we are determined to push further down the road to accessibility. With this in mind, we will strive to ensure full accessibility of all modern dynamic user interface elements. We will, first and foremost, ensure full accessibility of Joomla’s backend so that those with disabilities can use Joomla to create, administer and maintain sites in barrier-free  

## Umbraco

* Community audit ([Improving the Accessibility of the Umbraco CMS Back Office - News - Sigma](https://www.wearesigma.com/news/improving-the-accessibility-of-the-umbraco-cms-back-office/))  found [151 issues](https://github.com/umbraco/Umbraco-CMS/issues/5277), which they are working through in a [Trello board](https://trello.com/b/MwD8xuz3/umbraco-accessibility)
* [GitHub issues tagged accessibility](https://github.com/umbraco/Umbraco-CMS/issues?q=is%3Aopen+is%3Aissue+label%3Acategory%2Faccessibility)
* A Dutch agency worked with Accessibility Foundation to make Umbraco more accessible and work towards ATAG and WCAG compliance: [Making Umbraco ATAG and WCAG-compatible](https://www.perplex.nl/en/blog/2017/making-umbraco-atag-and-wcag-compatible/)

## Typo3

* [Typo3 Accessibility Initiative](https://typo3.org/community/teams/typo3-development/initiatives/typo3-accessibility-initiative/)