# Adding your files to the repo

When adding your documents to the page, please follow the naming conventions (which includes folder names and organization information) below! Make sure you create a feature branch, and name it whatever you want. When you push your branch to GitHub, make sure you push using the same name to create a remote repository. Then, you can come over here to GitHub to create a pull request! Make sure you use the following commands:

## ◄ ~ Commands you will *need* to use ~ ►
`git switch main`
>  This will make sure you're on the correct branch, before pulling any updates.

`git pull origin main`
>  This will make sure you local copy of main is up to date.

`git switch -c <YourBranchName>`
>  This will create and move you to a copy of main, name it whatever you want. Do your work on this branch.

`git branch`
>  This command will tell you what branch you're on, and what branches you have a local copy of. 

`git add .`
>  This command will make sure all of changes are stage for commit

`git commit -m "write a short commit message"`
>  This will officiate your changes

`git switch <YourBranchName>`
>  This command will make sure you're on the correct branch, before you push to GitHub.

`git push origin <YourBranchName>`
>  This command will create a branch on GitHub, with all of your changes.


# Here's the naming conventions we'll follow.
## HTML
- [ ] For your recipe HTML page. Rename it as such: `index.html` > `[Firstnameletter]-[dish].html`

For example, my recipe is **eggplant** parmesan, but the E is for eggplant.  `index.html` > `e-eggplant.html`
Place your HTML files into the HTML folder at web-root. It should look like `html/e-eggplant.html`

## CSS
- [ ] For your recipe CSS page. Rename it as such: `style.css` > `[dish]-style.css`

For example, my recipe is **eggplant** parmesan, I'll just use the eggplant part though. `styles.css` > `eggplant-style.css`
Place your CSS files into the same CSS folder that the index style sheet is in. It does not need to be in it's own isolated folder, unlike your images. It should look like `CSS/egglpant-style.css`

## Images
- [ ] For your images, put them __all__ into a **separate** directory or folder and rename it as such: `images` >  `[dish]-images`

For example, my recipe, still being eggplant parmesan, will be `eggplant-images`.
THEN place your new images folder inside of the main images directory/folder. From web-root, it should look similar to `images/eggplant-images/file.png`

##
#### Remember
- Be sure to **use all lower case, and hyphens**. Not under_score nor camelCase. 
- Don't forget to update the address of your CSS files and images throughout your html page.
- Also, don't forget to update the `src=""` attribute of your `<img>` tags.
- Update the index.html page to point to your recipe.
- Update your recipe page to point to index.html
- **Make sure you update the validation screenshot of our index.html page!**