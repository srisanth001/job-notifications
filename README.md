# Openings

A static job and internship directory. No build step.

## Push to GitHub
Create an empty repository on github.com, then run this in this folder:

    git init
    git add .
    git commit -m "Add job finder site"
    git branch -M main
    git remote add origin https://github.com/YOUR-USERNAME/openings.git
    git push -u origin main

## Deploy on Vercel
1. Sign in at vercel.com with GitHub.
2. Add New > Project, then import the repository.
3. Framework preset: Other. Leave the build command empty.
4. Click Deploy. Later pushes to main redeploy automatically.

## Edit companies
In index.html, add a line to the C list: Name|top, other or gov|role codes|careers URL without https://
