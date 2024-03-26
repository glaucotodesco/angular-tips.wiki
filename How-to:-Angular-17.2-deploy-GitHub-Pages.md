

1. Open angular.json file

2. Change:

` 
 "outputPath": "dist/cad-aluno",
`

to

`   "outputPath": {
                "base": "docs",
                "browser": ""
              },
`

3. In GitBash build the project:

`
ng build  --base-href /repo_name/
`

Obs: change repo_name to your repository name. Keep both /

4. In GitHub configure pages options of your repository to:
    branch: main
    folder: docs

5. Commit and push your repository

6. In GitHub of your repository look at Actions Item Menu.
   All Green, ok! 
   Click in pages link to open your Angular Application.




