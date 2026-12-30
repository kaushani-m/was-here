# Was here

A wall with the name of everyone who made it through their first pull request.
Add yours.

## Before you start

You need [Git](https://git-scm.com/downloads), a [GitHub account](https://github.com/signup),
and the [GitHub CLI](https://cli.github.com). Then tell Git who you are, once per computer:

```sh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
gh auth login
```

Your name and email are saved in every commit, and anyone can read them. To keep your
email private, use the `noreply` address from <https://github.com/settings/emails>.

## Add your name

1. Press **Fork** at the top of this page. That makes your own copy on GitHub.

2. Download your copy, and start a branch for your change:

   ```sh
   git clone https://github.com/YOUR-USERNAME/was-here.git
   cd was-here
   git switch -c add-my-name
   ```

3. Open `names.json` and add your name at the end. The line above yours needs a comma.

   ```json
   [
     "Kilroy",
     "Rackin"
   ]
   ```

4. Save it in Git, and send it to your copy on GitHub:

   ```sh
   git add names.json
   git commit -m "Add Rackin"
   git push -u origin add-my-name
   ```

5. Open your copy on GitHub. Press **Compare & pull request**, then **Create pull request**.

Once it's merged, your name appears on the site within a few minutes.
