Welcome to the cmtk wiki!

# Use *cmtk* as a git submodule
## Add *cmtk* as a git submodule
` git submodule add --name cmtk -b release/0.12.1 -- https://github.com/arapelle/cmtk.git external/cmake/cmtk`
## Update *cmtk* submodule branch
`git submodule set-branch -b release/0.12.1 cmtk`

Update your repository with: `git submodule update --init --recursive --remote`
