**Do not edit `publications.html` directly!**

Instead:

You publication information should be in the BibTeX format. Here is a template (DOI and URL links are wrong here, just an example):
```
@article{macklin2017dina,
  title = {DINA: Open Source and Open Services-A Modern Approach for Sustainable Natural History Collection Management Systems},
  author = {Macklin, James and Gl{\"o}ckler, Falko and Hoffmann, Jana and Ronquist, Fredrik and Daume, Stefan and Haston, Elspeth},
  journal = {Biodiversity Information Science and Standards},
  year = {2017},
  publisher = {Pensoft Publishers},
  doi = {10.1.1/jpb001},
  url = {http://dx.doi.org/10.1.1/jpb001}
}
```

Provided these prerequisites are met, the needed steps are:

1. Edit the `pub.bib` BibTeX database file by adding the new article info or changing the info of a preexisting article.
2. Regenerate `pub_bib.html` and `pub.html` with the `bibtex2html` tool. To install the tool on Debian*
```
sudo apt-get update -y
sudo apt-get install -y bibtex2html
```
4. Replace the HTML table in `publications.html` with the newly generated version from `pub.html`.
5. Commit and push your changes.
```
git commit -a -m "Editted publications."
git pull
git push
```