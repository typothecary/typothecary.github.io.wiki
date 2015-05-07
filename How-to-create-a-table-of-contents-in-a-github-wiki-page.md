## Example using :universal_toc 

:universal_toc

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
* [Some notes](#somenotes) -- two word heading without an explicit anchor, doesn't work
* [Some other notes](#someothernotes) -- with an explicit anchor does work
* [Some other notes 2](#someothernotes2) -- with an explicit anchor does work, alternative method 

##You have to hand-code it

I guess documentation in markdown is never meant to exceed a single panel because there doesn't seem to be an automatic way to build an inline table of contents. You have to write it out by hand. Which to me is stupid and a step backwards (why should a human being have to do something that a machine can do quicker and easier? but hey, that's just me). 

Here is the markdown for the example table of contents above: 

              *  [Application](#application)
              *  [Some notes](#somenotes)
              *  [Some other notes](#someothernotes)

#### How it manages inline links

* The github wiki will generate an automatic anchor for single word headings. So, for example, a link built like this 

            [Application](#application)

will link to a properly-styled heading such as this: 

             ###Application

:warning: The wiki renderer will not generate an automatic anchor for headings comprised of multiple words. So this will NOT work: 

            [Some notes](#somenotes)

             ###Some notes

What you have to do in that case is embed an old fashioned anchor above or around the heading:
           
            <a name="someothernotes" />
             ###Some other notes

or something like this (alternative method' more typing but it won't be easily separated from its text):

            ###<a name="someothernotes">Some other notes</a>            

##Example 1

Scroll to the top and click the links in the example toc. 

###Application

_Latine docendi an pri, eum probo voluptatum argumentum cu. Vidit latine democritum at est. Nec luptatum expetenda te. Vocent aperiam concludaturque sea ea, nec labitur quaeque platonem ex._

##Example 2

###Some notes
(without the anchor - the link in the toc at the top of the page to this heading doesn't work)

_Ferri gubergren constituam mel at, id movet utroque qui. Sumo simul ne eum, te eos fabellas delicata iudicabit. Eu sit detracto reprehendunt. Ex quo nostro eirmod consectetuer, has ea aliquid tincidunt intellegebat, veritus phaedrum te cum. Ex nobis perpetua pro._

##Example 3       

<a name="someothernotes" />
###Some other notes
(with the anchor above)

###<a name="someothernotes2">Some other notes</a>
(with the anchor wrapping the text)

_Autem homero pro et, his appetere erroribus ad, detracto vivendum gubergren in est. Ea tota choro repudiandae pri. At nec aliquip volumus democritum, ea est mollis assentior neglegentur._