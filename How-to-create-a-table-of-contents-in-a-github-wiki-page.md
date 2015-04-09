##Example table of contents
* [Application](#application) -- single word heading works without an anchor
* [Some notes](#somenotes) -- two word heading without an explicit anchor, doesn't work
* [Some other notes](#someothernotes) -- with an explicit anchor does work

##You have to hand-code it

I guess documentation in markdown is never meant to exceed a single panel because there doesn't seem to be an automatic way to build an inline table of contents. You have to write it out by hand. Which to me is stupid and a step backwards (why should a human being have to do something that a machine can do quicker and easier? but hey, that's just me). 

Here is the code for the example table of contents above: 

              *  [Application](#application) -- single word heading works without an anchor
              *  [Some notes](#somenotes) -- two word heading without an explicit anchor, doesn't work
              *  [Some other notes](#someothernotes) -- with an explicit anchor does work

#### How it manages inline links

* The github wiki will generate an automatic anchor for single word headings. So, for example, a link built like this 

            [Application](#application)

will link to a properly-styled heading such as this: 

             ###Application

:warning: The wiki renderer will not generate an automatic anchor for headings comprised of multiple words. So this will NOT work: 

            [Some notes](#somenotes)

             ###Some notes

What you have to do in that case is embed an old fashioned anchor above or around the heading:
           
            <a name="someothernotes"></a>
             ###Some other notes

or something like this: 

            ###<a name="someothernotes">Some other notes</a>            

##Example 1

###Application


##Example 2

###Some notes
(without the anchor)

##Example 3       

<a name="someothernotes"></a>
###Some other notes
(with the anchor)