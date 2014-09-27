# Editing Pages
## Adding content
Most of the page on the site are written in [Markdown](http://daringfireball.net/projects/markdown/syntax), a simpler alternative to HTML. Pretty much everything in the page can be changed except for the set of two lines of `---` at the top of the page. Those are [used by Jekyll](http://jekyllrb.com/docs/frontmatter/) to keep track of information about the pages on the site. The information between the lines can be changed (like `title: foo`, or `layout: bar`). 

After making changes, make sure to spot check the live website for any problems. One thing to look out for is that apostrophes might show up as a few non-alphanumeric characters; in that case, use `&#39;` instead.

# Adding things
## Adding pages

## Adding sections

# Removing pages
Removing a page is pretty easy: delete the page's file. Make sure that it's the right file before you delete it. 

If you're removing an entire section of pages, delete the folder with that section.

In both cases, try to remove all the links to pages that might not exist anymore.