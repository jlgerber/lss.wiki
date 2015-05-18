# LSS
## Intro

This implementation of lss in golang is my first project in this language. It is admittedly more than a bit stinky and lacking in golang-isms. For instance, I don't make use of interfaces nearly enough. Or at all really. Which is a shame. Mark it up to learning.

Also, I really should be using channels and goroutines a lot more. And I plan to at some point.

Not that any of this is really important. What *is* important is that I am learning go. That is the whole point. Oh, and I have created a version of lss which works passably. Also important, because I am asking applicants to do the same thing....

## The Problem

In any VFX pipeline, you have a large number of sequential files, each representing a state at a frame. These files could be image files or geometry caches; it doesn't really matter. What does matter is that we wish to present these files in a terse form when ls'ing in a target directory. Hence **lss**. 

So what is a *terse form* you might ask? Well, I will tell you. A terse form is one in which a range of files differing only by frame number is represented as a single string on the output of the **lss** command. In place of the frame number, we substitute a %0#d, where # is the number of padded 0's we wish to insert, in the case of padded frame numbers, and a simple %d in the case of unpadded numbers. 

So, for example, with four padded numbers, you might have **foo.%04d.jpg** and with unpadded numbers you might have **foo.%d.jpg***. 

That is pretty simple, although not particularly useful. What does make this a bit more useful is the inclusion of the frame range after the previously described string. This frame range represents contiguous frames as **start**-**end** and discontinuous frames as **frame**,**another**. Of course, these may be combined in any way needed to describe the frame range we are rendering.

Anther example. Given the following files in a directory, let's see how lss renders them:

    >>ls
    foo.001.jpg foo.002.jpg foo.003.jpg foo.005.jpg foo.007.jpg foo.008.jpg
    >>lss
    foo.%03d.jpg 1-3,5,7-8

For those of you unfamiliar with the domain, there are a number of programs which can read this form, which is a real bonus. Among them is RV, an industry standard playback application which a lot of folks use.

There are some ground rules to make our job a bit easier:

* Frame numbers are separated from the preceding characters in a filename by a period. So foo.1 is the first frame of foo.%d but foo_1 is, well, version 1 of foo perhaps. ( I am going to change this in a future version ) 
* File names never start with a number
* A directory may consist of files which are both padded and unpadded. However, padded numbers are greedy.  
    * This means that foo.9 foo.09 foo.10 will result in foo.%d 9 and foo.%02d 9-10 