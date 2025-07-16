Anyone can suggest content for the www.basketlummen.be website. But before you can do so, you must ensure that you have a github account. If you don't, sign up on https://github.com/join for a free account.

## Suggest a new partner

Go to the tab called `Code` on https://github.com/BasketLummen/Website.

Navigate to the correct location.

* **Partners**: `_partials > partners.html`

Click `Edit this file` to suggest changes to the content of the partners file.

Each line that starts with `<li>` and ends with `</li>` is a partner visualization that will appear on both the home page as well as in the partners page.

The term `li` stands for list item.

Inside the list item you will find an anchor tag, that starts with `<a>` and ends with `</a>`, this is a link. If the partner has a website you can add its address in the `href` attributed of the link.

Inside the anchor, there is yet another tag, `<img />`. This tag does not have a closing tag though. Using its `src` attribute you can specify the location of the partner image. 

To learn how to upload images, refer to [How to add images to content](how-to-add-images-to-content)

## Create pull request

Once the new partner is added you can propose to include it into the website by selecting the option `Create a new branch for this commit and start a pull request` at the bottom of the page.

In the text fields above, describe what the suggested document is about. E.g.

* `Add partner`
* `Adding partner XYZ`

Supply a name for the branch of this pull request: suggested name should be in the `title-with-dashes` format.

Then click: `Commit new file`

Once the pull request is committed, it's up to the reviewers to review the content and approve it, or request changes. If you want a specific reviewer to review the content, you can select this person in the top right corner in the reviewers pane.
