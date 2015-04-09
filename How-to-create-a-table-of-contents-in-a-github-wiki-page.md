##Example table of contents
* [Application](#application)
* [Some notes](#somenotes) -- without an anchor, doesn't work
* [Some other notes](#someothernotes) -- with an anchor does work

## How Github wiki manages inline links

This page talks about github-flavoured markdown. 

* The wiki will generate an automatic anchor for single word headings. So, for example, a link built like this 

            [Application](#application)

will link to a properly-styled heading such as this: 

             ###Application

:warning: The wiki renderer will not generate an automatic anchor for headings comprised of multiple words. So this will NOT work: 

            [Some notes](#somenotes)

             ###Some notes

What you have to do in that case is embed an old fashioned anchor above the heading:
           
            <a name="someothernotes"></a>
             ###Some other notes

Example 1

###Application

Example 2

###Some notes
(without the anchor)


Example 3       

<a name="someothernotes"></a>
###Some other notes
(with the anchor)