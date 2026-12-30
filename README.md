# dark-factory-sandbox

Disposable GitHub target for [dark-factory](https://github.com/jeremywhiteford/dark-factory).

Use this repository only for live read tests of merge-loop planning. Do not put secrets, client data, or real product code here.

## Live test

1. Create a fine-grained or classic PAT with read-only access to this repository.
2. Export it locally as `DARK_FACTORY_GITHUB_TOKEN`. Do not paste the token into chat.
3. Point dark-factory at this repository with `--github-repo jeremywhiteford/dark-factory-sandbox`.

You can delete and recreate this repository at any time.

## Sample pull request

This open PR exists so dark-factory can plan against a real request.
