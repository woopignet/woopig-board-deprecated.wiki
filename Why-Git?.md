First and foremost, we've started using it at work as a critical component of what we do, and just like through Woopig's history, I've used this place to either learn things or get better at them. So using Git isn't a requirement at this point, it's just practice on the right way to do things.

Eventually, we won't have to FTP anything up to the server. It will make its way through Git and then be pushed up to the webserver. I still have to set up automation that will accomplish this.

The new way to push things to the server will follow this flow:
* make a new branch for whatever it is you're working on
* make the code changes in your branch
* commit changes to Git
* push the updated branch back to the Git server
* submit a "pull request" to merge the new code into the existing code base

A pull request will compare your branch changes to the existing code. It will show you exactly what is being changed and if the change creates any issues in the code. If so, it's easy to resolve those and then approve the pull request. If no issues, then it's just a pull request approval.

This is where the upcoming automation comes in. With automation, pull request approvals will automatically move the changes to a defined destination. If we want pull requests from the development branch to the QA branch automatically, I just have to set up automation rules that do that. I don't know that we need full dev/qa/production branches. Right now all I'm doing is creating my own branch from 'main', which is the production code branch, making changes and then pushing the changes to 'main'. After automation, the changes in the 'main' repository will push to the cloned 'main' repository on the webserver automatically.

Plus another big component is easy reversion to a point in time. If you're working with something and push it up to the server and things fall apart. All you have to do is revert back to the last commit before your change and it will restore the code to that point.

It's all good stuff. Maybe a little overbearing for a site that has 100 people on it, but it's a good skill to have.