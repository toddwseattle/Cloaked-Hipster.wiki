Adding a Graphic to  a GitHub Wiki
--------------------------------------
Issues let you drag and drop images in; but wikis don't.  That said; GitHub Wikis are git repositories so you can make that work for you.
 
# Create a Web capable Image File

Step 1:  Create your graphic as a PNG, Image or GIF.  This can be done in powerpoint and then save the slide as a png for example; or even paint.

# Clone your Wiki locally
Step 2:  make sure you have cloned your wiki locally.  To do this, find the github address to clone from.   Open the wiki page, and copy the address in the area below on the right of the page

3.	Open a a github posh-git powershell on windows or bash or other shell on mac (i haven't tried on mac so YMMV.   Move to the directory where you want to store the repository locally.   Github wiki's have the name of your repository with a `.wiki`

4.  Cloning this repository into a local directory `mynewapp.wiki`:
	git clone https://github.com/toddwseattle/Cloaked-Hipster.wiki.git mynewapp.wiki

5.	It will look something like this locally:

