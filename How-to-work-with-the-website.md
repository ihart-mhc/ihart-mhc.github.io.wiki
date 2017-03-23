# Running the site locally

Setup: `gem install jekyll bundler` to install dependencies.

Run the site locally: `bundle exec jekyll serve`, and the site will be available at [localhost:4000](http://localhost:4000). Add the `--watch` option to automatically regenerate the site when you change a file.

(If this doesn't work, check [this page](http://jekyllrb.com/docs/quickstart/) for anything that might have changed.)

# Editing Pages
## Changing content
Most of the page on the site are written in [Markdown](http://daringfireball.net/projects/markdown/syntax), a simpler alternative to HTML. Pretty much everything in the page can be changed except for the set of two lines of `---` at the top of the page. Those are [used by Jekyll](http://jekyllrb.com/docs/frontmatter/) to keep track of information about the pages on the site. The information between the lines can be changed (like `title: foo`, or `layout: bar`). 

After making changes, make sure to spot check the live website for any problems. One thing to look out for is that apostrophes might show up as a few non-alphanumeric characters; in that case, use `&#39;` instead. The escape character `\` can also be used, for example with double quotes: `\"`.

## Renaming pages
Renaming a page is as simple as renaming a file. Do not rename the index page, since that is how main section pages show up on the website. After renaming a page, try to find all of the links to that page and change them to point to the page's new location.

# Adding things
## Adding pages
Creating a page is as simple as creating a file. The file can be named anything except index; accepted file types include HTML (.html) and Markdown (.md). If the file is supposed to show up on the website, it needs to have the two sets of `---` as the first few lines of the page. The file should be placed inside the folder corresponding to the appropriate section for the page (ie, if it's a page on how to use an application, put it under the documentation folder). 

If the page isn't an index page, it will show up at ihart-mhc.github.io/foo/bar.html, where foo is the name of the section, and the page was named `bar.md` or `bar.html`. Check that the page appears where you think it should, and then link to it somewhere appropriate.

## Adding sections
Create a folder in the top level of the repository. The name of the folder will show up in the url. Place a file named `index.md` (or, if you prefer, `index.html`) inside the directory. If the folder/section is named foo, that page will show up when someone navigates to ihart-mhc.github.io/foo. For adding other pages to the new section, follow the instructions above about adding pages.

If you want the section to show up in the navigation bar at the top of the website, edit _includes/header.html and add the link under the div with id="ihart-navbar". It should be of the form `<li><a href="/FOO">FOO BAR</a></li>`, with "/FOO" as the link to the page, and FOO BAR as the text to appear in the navbar. 

# Removing pages
Removing a page is pretty easy: delete the page's file. Make sure that it's the right file before you delete it. 

If you're removing an entire section of pages, delete the folder with that section.

In both cases, try to remove all the links to pages that might not exist anymore.