If you don't want to use HTTPS authentication with Personal Access Tokens (PATs), then the alternative is using an SSH key. The process is very straightforward. 

## Check for Existing SSH Key

If you have used the server before, an SSH key may already exist. Follow [these instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys?platform=linux) to check for an existing key. Make sure you select the correct operating system at the top for relevant instructions. 

If you already have a key, skip the following section and go to [adding it to your GitHub account](#add-ssh-key-to-your-github-account).

## Generate a New SSH Key
Follow [these instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to generate a new SSH key. 

## Add SSH Key to Your GitHub Account
Follow [these instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?tool=webui#adding-a-new-ssh-key-to-your-account) to add your SSH key to your GitHub account. This will enable you to clone repositories without dealing with PATs. 

## Cloning Repositories via SSH
To clone a repository, you'll need to copy the SSH URL instead of the HTTPS URL which is the default. For example:
![SSH cloning URL](https://github.com/user-attachments/assets/8726ac8b-614e-42db-9416-a7850f056453)
