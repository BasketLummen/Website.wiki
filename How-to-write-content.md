Anyone can suggest content for the www.basketlummen.be website. But before you can start writing content, you must ensure that you have a github account. If you don't, sign up on https://github.com/join for a free account.

## Create a new markdown document

Go to the tab called `Code` on https://github.com/BasketLummen/Website.

Navigate to the correct location for the content type that you want to create.

* **Blog posts**: `blog > _posts`
* **News items**: `news > _posts`
* **Landing page**: e.g. `athenas > index.md`

Click `Create new file`.

## File name

File names should be in the format: `yyyy-mm-dd-title.markdown` where all spaces in the title are replaced by the `-` sign and the date represent the date that the content item should become visible on the site.

## Document header

The first section of the document must contain metadata similar to: 

```
---
layout: post
title:  "Basketba(bbe)l: Interview nieuwe coaches"
date:   2017-04-19 08:40:00
description: "Interview nieuwe coaches".
permalink: /blog/interview-nieuwe-coaches/
---
```

This metadata is used by the blog engine to generate the correct pages and has the following meaning.

* layout: Defines the structural layout of the page, the value should always be `post`
* title: The text that needs to be shown as a title, it is used both in listings as well as on the page itself. It's advised to keep this short and to the point.
* date: The date that the post should be published, in `yyyy-mm-dd hh:mm:ss` format.
* description: The description added to the generated page. This description is used in listings. It's advised to keep the description between 2 and 3 sentences.
* permalink: The link to the content item, should be `/blog/title-with-dashes` or `/news/title-with-dashes` depending on the content type.

## Document body

The body of the document should be formatted using Markdown notation, this is a simple notation and often used to edit online content. The blog engine will transform this format into necessary HTML code when publishing. Please refer to the [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for a quick overview of the syntax.

Suggested standard document layout (main title will automatically be derived from metadata header when published)

```
Introductory text, lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus scelerisque tincidunt risus, consectetur pharetra lectus rhoncus nec. Quisque ornare, eros ut tempor lacinia, nunc lacus rhoncus augue, id tincidunt justo turpis non orci. Aliquam sagittis bibendum commodo. Donec at urna ligula. Proin vehicula efficitur tellus non rutrum. Phasellus suscipit quam a porttitor tincidunt. Sed consequat dolor id sem tristique vestibulum. Proin id dapibus mauris. Sed velit magna, consectetur et pulvinar lobortis, convallis vel lorem. Vestibulum convallis tincidunt turpis, vitae gravida eros interdum nec. Donec viverra sed nibh iaculis mollis.

## Subtitle

Mauris odio nulla, facilisis eu maximus sed, vestibulum eu dolor. Phasellus quis facilisis nisi. Vivamus viverra pulvinar commodo. Pellentesque eget augue non enim imperdiet condimentum. Sed eu tristique ligula. Etiam id lorem nunc. Sed nec ultrices orci. Pellentesque maximus ultrices purus. Sed condimentum, enim id finibus tempus, urna sapien auctor lorem, sit amet facilisis nisl nisi feugiat ex. Duis pulvinar sollicitudin est non facilisis. Mauris fermentum tellus eu purus vehicula posuere. Nunc a neque et est hendrerit efficitur vitae non mauris. Proin sem odio, gravida at nisi vitae, mollis vestibulum orci. Sed a urna nisl.

## Subtitle

### Sub sub title

Vivamus quam orci, pharetra vitae suscipit ut, eleifend id tortor. Morbi sollicitudin tincidunt mollis. Aliquam at mi in sapien imperdiet sodales. Etiam ullamcorper, erat sed posuere pulvinar, odio neque porttitor arcu, sit amet rhoncus elit turpis ut arcu. Fusce hendrerit sapien ac est convallis, eget euismod orci posuere. Ut viverra eleifend lacus et euismod. Nulla facilisi. Curabitur tincidunt finibus sapien, luctus eleifend mauris gravida finibus. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Duis lobortis, sapien sed mattis aliquet, magna lorem ullamcorper mauris, at accumsan felis libero et dolor.

### Sub sub title

Nullam aliquam eu enim id mattis. Aenean vel ullamcorper erat, a finibus orci. Nulla facilisi. Aliquam interdum ut nisl ac fringilla. Donec laoreet sodales leo non pellentesque. In sed sapien vitae enim iaculis pulvinar at sed arcu. Nunc lacinia molestie nisi. Integer blandit vel dolor ac dapibus. Donec feugiat ullamcorper lobortis. Sed pretium orci ex, in sagittis nisi ultrices in.

Etiam hendrerit ultricies sapien, vitae euismod lacus fermentum viverra. Nunc commodo ex id efficitur elementum. Cras a fermentum nulla, nec rhoncus enim. In luctus orci eget justo laoreet condimentum. Sed sodales lacus eu nulla rutrum venenatis. Curabitur vehicula venenatis turpis in sodales. Nulla gravida non nibh at pretium. Aliquam ullamcorper diam purus. Pellentesque ac malesuada arcu. Sed viverra, augue semper vestibulum accumsan, lorem sem iaculis orci, vel consectetur risus arcu sed enim. In fringilla convallis ultricies. Nullam pellentesque mauris et neque congue consequat.
```

Use the `Preview` tab to validate what the Markdown will look like once translated by the blog engine. Note: Github and the blog engine do not render the markdown in exactly the same way, the preview results may be different from what will eventually be shown on the website. The meaning of the markdown syntax is the same for both though.

## Create pull request

Once the initial text is created you can propose to include it into the website by selecting the option `Create a new branch for this commit and start a pull request` at the bottom of the page.

In the text fields above, describe what the suggested document is about. E.g.

* `Basketba(bbe)l october`
* `This time the basketba(bbe)l introduces our new coaches`

Supply a name for the branch of this pull request: suggested name should be in the `title-with-dashes` format.

Then click: `Commit new file`

Once the pull request is committed, it's up to the reviewers to review the content and approve it, or request changes. If you want a specific reviewer to review the content, you can select this person in the top right corner in the reviewers pane.
