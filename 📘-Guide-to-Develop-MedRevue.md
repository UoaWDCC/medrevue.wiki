# 🌱 Creating a New Branch

When starting work on a new feature, bug fix, or any change, **always create a new branch** from the `dev` branch.

## 🛠️ Steps to Create a New Branch

1. **Switch to the `dev` branch**  
   Make sure you're working from the latest version of the development branch:
   ```bash
   git checkout dev
   git pull origin dev
   ```

2. **Create a new branch**  
   Use one of the standard prefixes to name your branch according to its purpose:
   - `feature/` – for new features  
   - `fix/` – for bug fixes  
   - `hotfix/` – for urgent fixes directly into production  
   - `chore/` – for maintenance or non-functional changes  
   - `test/` – for testing or experimentation  
   - `release/` – for preparing a release

   Example:
   ```bash
   git checkout -b feature/add-login-page
   ```

3. **Push the new branch to remote**
   ```bash
   git push -u origin feature/add-login-page
   ```
