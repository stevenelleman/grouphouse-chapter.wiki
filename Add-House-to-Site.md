Adding a new house to the site takes a few steps: 

1. Clone this repo locally and make a new branch: `git checkout -b <your initials>/add-house/<house name>`
2. Add a new directory in `public/images/houses`, name it the value of the highest directory number plus one. 
3. Add banner image to this directory. Make its resolution size and dimensions the same as the other images.  
4. Add house info to `src/data/houses.json`. This info will be used to add a new house section on the site. 
5. Run `yarn install` and `yarn start` to ensure the change came out as expected. If so, take a screenshot which will be used in the PR. 
6. Commit changes, add a commit message of form: `Added house to site: <house name>`
7. Push changes and make a PR. Please include the screenshot from step (5). 

At this point we'll review the PR. If changes need to be made we'll add comments and request changes. Once approved our Github Actions should handle redeployment. 