## Example using `[[_TOC_]]`

[[_TOC_]]

The `[[_TOC_]]` idea comes from the [Gollum wiki documentation](https://github.com/gollum/gollum/wiki) which is, apparently, the engine that powers the github wiki. But it doesn't seem to be enabled for Markdown. Someone on stackoverflow says it does work for Mediawiki syntax.

## Script solution 

* [A GitHub README table of contents Service](http://brettterpstra.com/2014/07/01/github-toc-service/)
"...a script that works from the command line or as a Service. You can pipe Markdown to it, run it on a file, or select it and change it in place with the Service. You just put a [toc] tag in your document where you want the Table of Contents to go, and then run it. Any headers found after the point where the tag is will be indexed and linked using GitHub-style IDs (dashes, lowercase, no other punctuation)."

* This might also be a solution: https://greasyfork.org/en/scripts/5541-github-toc/code

# Doing it manually

##Example manual table of contents

* [Application](#application) -- single word heading works without an anchor
* [Some notes](#some-notes) -- multi-word heading with dash added between the words

##You have to hand-code it

I guess documentation in markdown is never meant to exceed a single panel because there doesn't seem to be an automatic way to build an inline table of contents. You have to write it out by hand. Which to me is stupid and a step backwards (why should a human being have to do something that a machine can do quicker and easier? but hey, that's just me). 

Here is the markdown for the example table of contents above: 

              *  [Application](#application)
              *  [Some notes](#some-notes)

#### How it manages inline links

* The github wiki will generate an automatic anchor for single word headings. So, for example, a link built like this 

            [Application](#application)

will link to a properly-styled heading such as this: 

             ###Application

:warning: The link iteself must be all lowercase, and you have to add dashes between words for multiple-word headings. Apparently this is perfectly obvious once you know how. 

            [Some notes](#some-notes)

             ###Some notes     

### The bit that I completely didn't get

When you're viewing a page (but not when you're editing it), a link icon appears when you hover over any heading. (In Windows, you can right-click the link and copy the link location). And that, apparently, is how people know to add the dashes to the inline tocs, because it's certainly [not in the documentation anywhere](https://help.github.com/articles/adding-links-to-wikis/). 

##Example 1

[Jump to the example toc](#example-manual-table-of-contents) and click the links to see it in action.

###Application

_Latine docendi an pri, eum probo voluptatum argumentum cu. Vidit latine democritum at est. Nec luptatum expetenda te. Vocent aperiam concludaturque sea ea, nec labitur quaeque platonem ex._

##Example 2

###Some notes

Example of a heading with multiple words. 

_Ferri gubergren constituam mel at, id movet utroque qui. Sumo simul ne eum, te eos fabellas delicata iudicabit. Eu sit detracto reprehendunt. Ex quo nostro eirmod consectetuer, has ea aliquid tincidunt intellegebat, veritus phaedrum te cum. Ex nobis perpetua pro._

_Autem homero pro et, his appetere erroribus ad, detracto vivendum gubergren in est. Ea tota choro repudiandae pri. At nec aliquip volumus democritum, ea est mollis assentior neglegentur._