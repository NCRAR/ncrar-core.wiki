If the repository visibility has been set to private, you will need to set up authentication so that you can clone these repositories. For private repositories, you may have to specifically request access to a particular repository. This page assumes that you have already [installed Anaconda Python](General-install-instructions) and have run `conda install git`.

1. If you don't already have a [Github](https://github.com) account, please create one.
2. Email Brad Buran and Sam Gordon with your Github username and the repositories you need access to.
3. Open up an Anaconda Prompt. Be sure the `base` environment is currently active by checking that `(base)` appears at the beginning of the prompt. Type `ssh-keygen` and follow the instructions. The default options are fine.
4. Copy the public SSH key that you just generated to the Windows clipboard.
```
clip < %USERPROFILE%\.ssh\id_rsa.pub
```
5. Follow the [instructions for adding a new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account). Since the key has already been copied to the Windows clipboard, you can just paste it using `Ctrl+V` (or right-clicking and selecting `paste`) when you get to the appropriate step.
6. Verify that you have read access to the remote repository.
```
git ls-remote git@github.com:NCRAR/ncrar-mysoftware
```