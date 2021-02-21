## Add To the Rotating Banners

There are four pieces to managing the banners that rotate at the top of the board.

![Banner Example](http://woopig.net/images/basketball-2021.png)

### Git
Create a new branch off the 'main' branch.

### Image
In whatever your favorite image editor might be, you want to end up with an output file sized 1260x130. Save this file to your Git repository at the following location: /Themes/woopig5/images/rotate/

### Code
Make sure your active Git branch is the new one you just created. Edit the file /Themes/woopig5/index.template.php.

Down a little after line 200 in the file, you will see code similar to this:

`	<td>
	<div id="mainmenu">' , template_menu() , '</div><div class="css-slideshow">
  		<figure> 
    		<img src="',$settings['images_url'],'/rotate/WP1a.png"/> 
		</figure>
		<figure> 
    		<img src="',$settings['images_url'],'/rotate/WP1b.png"/> 
		</figure>
		<figure> 
    		<img src="',$settings['images_url'],'/rotate/basketball-2021.png"/> 
		</figure>
		<figure> 
    		<img src="',$settings['images_url'],'/rotate/football-2020.png"/> 
		</figure>
	</div></td>`

This code is how to identify which of the banners in the 'rotate' directory will be included in the rotation. Copy from the start of the figure tag through the close of the figure tag and paste to create a new entry. Put the name of any files you want to include in the rotation in the path.

### Git
GitHub should be telling you that there are files in the repository that changed and need to be pushed to the remote branch. In the application, commit the changes, and then push to origin on the remote repo (GitHub.com/woopignet). You will then be prompted to create a 'Pull Request' which is a process that will incorporate your changes into the 'main' branch, which should mirror our 'production' version of the code.

At some point, we might be able to automate the process so that when a pull request is completed, it writes the changes to the Woopig web server. We'll see.

### Push to WebServer
Now that Git is up to date, push the changed files to the webserver so people will actually see the changes. Do this the same way you always have with an FTP client.