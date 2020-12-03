Before you begin you need the following items:

* Title (Preferred Style for Now is Capitalized with U.S.-International Spelling),
* Date (Swedish style, e.g. 2020-11-19),
* Image (width: 200px),
* Text in HTML Format (no headings).

Steps:

1. Pull the latest version of the repository from `https://github.com/ronquistlab/ronquistlab.github.io`
2. Edit the `index.html`. Note: `feed.xml` does not work in the moment, unfortunately. Use the template that follows.
3. Copy the image to the `images` directory.
4. Commit `index.html` and the image to source control and push to GitHub.

That's it.

Template for the news item. Replace NEWS-ID, FILENAME, DATE, TITLE, and TEXT with prepared items.
```
<img id="NEWS-ID" class="image portrait" src="{{ site.baseurl }}/images/FILENAME" alt="IMAGE CAMPTION" width="200"/>
<p><strong>TITLE</strong><br />
DATE<br /><br />
<p>TEXT</p>
<div class="hr-section"></div>
```