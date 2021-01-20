# Adding an entry in the wiki

**Please do not hesitate to add or edit entries in this wiki.**

## Adding a table of content

Table of Contents:

- [Creating a new page](https://github.com/machines-in-motion/machines-in-motion.github.io/wiki/wiki_contribution#for-creating-a-new-page)
- [Editing a page](https://github.com/machines-in-motion/machines-in-motion.github.io/wiki/wiki_contribution#editing-a-page)
- [Adding images and docs](https://github.com/machines-in-motion/machines-in-motion.github.io/wiki/wiki_contribution#adding-images-and-pdfs-and-other-documents)
- [Adding a table of content](https://github.com/machines-in-motion/machines-in-motion.github.io/wiki/wiki_contribution#adding-a-table-of-content)

The link address is obtain by clicking on the icon appearing when you pass your mouse over the title.

## For creating a new page:
- Click on the `New Page` button

[[pictures/home/create_new_page.png]]

- Edit the title (markdown file name), it NEEDS to be formatted like this: `my_title_which_is_the_markdown_file_name`)

[[pictures/home/new_page.png]]

- Edit the side bar (click on the pen button)

[[pictures/home/side_bar.png]]

- Add a link to your new page using a link (see below). While editing the side bar you have plenty of examples for linking your page.
  A link is done like `[[ Some text | my_title_which_is_the_markdown_file_name ]]`

[[pictures/home/side_bar_edition.png]]

## Editing a page:
- Just click on the edit button (the pencil)
- Click on "Save the page". (**not on new page** ;) )

## Adding images and pdfs and other documents:

Clone the wiki locally:
```
git clone git@github.com:machines-in-motion/machines-in-motion.github.io.wiki.git
cp ~/Pictures/my_pictures.png machines-in-motion.github.io.wiki/pictures/
cp ~/Documents/my_doc.pdf machines-in-motion.github.io.wiki/documents/
git add --all
git commit -m "adding documents and pictures"
git push
```
Create the folder if necessary ;)
Then link your image by using the github interface.

## Thank you for your participation!
