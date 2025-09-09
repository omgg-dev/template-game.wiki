![A successful "Unity Game Tester" step showing the Test Result summary and Code Coverage files created.](https://github.com/user-attachments/assets/486038c0-a029-49d9-8315-843f86e16995)
![A successful "Unity Game Builder" step showing the Build and the installer of the game created.](https://github.com/user-attachments/assets/a50af2e6-f582-4852-8c58-27285990b30b)

# **CI/CD Workflows**

This page explains the **Continuous Integration / Continuous Deployment (CI/CD)** setup used in this template to build and export Unity games automatically.

---

### 🎯 Purpose

The CI/CD workflow automates:
1.  **Repository Cleanup** – Deletes old artifacts and Unity cache to reduce repository size.
2.  **License Validation** – Ensures the Unity license is valid before building.
3.  **Automated Game Building** – Uses game-ci/unity-builder to export the game as a folder with an executable.
4.  **Artifact Storage (Build)** – Makes the built game available for download in the workflow artifacts.
5.  **Automated Test Running** – Runs unit tests to verify project stability.
6.  **Artifact Storage (Tests)** – Stores test results and coverage reports.
7.  **Installer Creation** – Builds an installer for the game (currently Windows with Inno Setup).
8.  **Artifact Storage (Installer)** – Makes the installer available for download.
9.  **Release Generation** – Creates a GitHub release including both the build ZIP and installer.

---

### 📂 Workflow File

The workflow is defined in:

```bash
.github/workflows/game-builder.yml
```

---

### ⚙️ Trigger Conditions

The workflow runs:
- **Automatically** on push to:
  - `main` branch
  - Any branch starting with `experimental/`
- **Manually** via the _Run workflow_ button in the GitHub Actions tab.

---

### 🔑 Required Secrets

Before running, the repository must have these secrets set in **Settings → Secrets and variables → Actions:**

| **Secret** | **Description** |
|------------|-----------------|
| `UNITY_LICENSE` | Unity license file (ULF) contents. |
| `UNITY_EMAIL` | Unity account email. |
| `UNITY_PASSWORD` | Unity account password. |


**⚠ Important:**
- Keep these secrets up to date.
- The license expiration date is currently set in `stopDate` inside the workflow file.
- **If you are unsure about what values to use or how to obtain them, contact:**
  [@PharaEthan](https://github.com/PharaEthan/) | Lead Developer | [ethan.hernou@gmail.com](mailto:ethan.hernou@gmail.com)

---

### 📜 Workflow Stages

**1️⃣ License Check**
- **Runs on:** `ubuntu-latest`
- **Purpose:**
  - Fails the workflow if the Unity license is missing.
  - Compares the current date to the `stopDate` variable to ensure it has not expired.

---

**2️⃣ Repository Cleaning**
- **Runs on:** `ubuntu-latest`
- **Purpose:**
  - Clean the Unity cache and old build artifacts.

---

**3️⃣ Build Game**
- **Runs on:** windows-latest
- **Uses:** `game-ci/unity-builder`
- **Target Platform:** `StandaloneWindows64` (extendable to other platforms).
- **Output:** Build folder with ZIP:
```bash
template-game/build/Build-StandaloneWindows64.zip # Example in a windows case.
```

---

**4️⃣ Artifact Upload (Build)**
- Uses `actions/upload-artifact` to store the `.zip` build file for download.

---

**5️⃣ Test Runner**
- **Runs on:** `windows-latest`
- Uses `game-ci/unity-test-runner`
- Uploads **test results** and **coverage reports** as artifacts.

---

**6️⃣ Installer Creation**
- **Runs on:** `windows-latest`
- Uses Inno Setup (`.iss` script) to generate an installer:
```bash
build/Installer/template-game.exe
```

---

**7️⃣ Artifact Upload (Installer)**
- Uploads the installer as a workflow artifact.

---

**8️⃣ Release Generation**
- Downloads build and installer artifacts.
- Creates a ZIP of the build folder.
- Creates a GitHub release containing:
  - Build ZIP
  - Installer executable

---

**Result:**
![A successful "Export Unity Game" step showing the game build, test result and installer created.](https://github.com/user-attachments/assets/1c667cf1-1c53-43c1-9706-19a5c4326c64)

---

### 🛠 Customization

- **Unity version** → Change `unityVersion` in the workflow file.
- **Docker image** → Update `dockerImage` to match your Unity version (source: [docker unity-ci](https://hub.docker.com/r/unityci/editor/tags)).
- **Project path** → Change `projectPath` to your Unity project folder (automatically changed when using `rename.ps1` renaming project script).
- **License expiration** → Update `stopDate` after renewing your Unity license.

### 📥 Downloading Artifacts

1.  Go to the **Actions** tab in the repository.
2.  Select the latest successful run of **Export Unity Game**.
3.  Scroll to the **Artifacts** section.
4.  Download:
    - **Build ZIP**
    - **Coverage Results**
    - **Installer executable**

!["Artifacts" section in the Actions run page.](https://github.com/user-attachments/assets/5445ee4a-c300-4943-89e2-514c66b61042)

---

### 📌 Notes

- If the license expires, the build will fail until the `UNITY_LICENSE` secret is updated.
- Always keep the Unity version aligned with OMGG’s development environment.
- If you add more platforms, update the **matrix** section in `buildGame` & `testRunner`.

---

### 📞 Need Help?

If you encounter any issues with this GitHub Action, **do not hesitate to contact:**
- [@PharaEthan](https://github.com/PharaEthan/) | Lead Developer | [ethan.hernou@gmail.com](mailto:ethan.hernou@gmail.com)