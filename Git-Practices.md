# 🛠 Team Git Workflow: GitHub Feature Branches

To keep our `develop` and `main` branches stable and "buildable" at all times, we follow a feature-branch workflow. Please follow these steps for every new task you take on.

---

## 1. Update Your Local 'develop' Branch
Before starting new work, ensure your local environment matches the team's latest code on GitHub.
1. Open **Visual Studio 2022**.
2. Click the branch selector (bottom right) and select **develop**.
3. Click **Fetch**, then **Pull** to download the latest changes from the GitHub repository.

## 2. Create a New Feature Branch
**Crucial:** Always ensure you are on the `develop` branch before creating a new branch to ensure your work starts from the most up-to-date codebase.

1. Click the branch name in the bottom right corner of Visual Studio.
2. Select **New Branch**.
3. **Name:** Use the format `feature/task#_your-feature-name` (e.g., `feature/001_login-validation`).
4. **Based on:** Double-check that this dropdown says **develop**.
5. Click **Create**.

> **[IMPORTANT]**
> Never commit directly to the `develop` or `main` branches. Always work within a `feature/` branch.

## 3. Commit Your Work
As you make progress, save your changes locally:
1. Go to the **Git Changes** tab.
2. Enter a clear, concise commit message (e.g., "Add validation logic to login form").
3. Click **Commit All**.

## 4. Push and Open a GitHub Pull Request (PR)
Once your feature is complete and tested:
1. Click the **Push** icon (up arrow) in Visual Studio to upload your branch to **GitHub**.
2. Navigate to our repository on **GitHub.com**.
3. You should see a yellow banner: *"feature/... had recent pushes [Compare & pull request]"*. Click it.
4. **Base Branch:** Ensure the "base" branch is set to **develop** (not main).
5. **Reviewers:** Assign at least one teammate under the "Reviewers" section on the right sidebar.

---

## 💡 Best Practices
* **Sync Daily:** If your feature takes several days, merge `develop` into your `feature/` branch periodically to resolve conflicts early.
* **Keep it Focused:** One branch should represent one specific feature or bug fix. 
* **Clean Up:** Once your PR is merged on GitHub, delete your feature branch (both on GitHub and locally) to keep the repository organized.