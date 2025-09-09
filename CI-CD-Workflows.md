![A successful "Unity Game Tester" step showing the Test Result summary and Code Coverage files created.](https://github.com/user-attachments/assets/486038c0-a029-49d9-8315-843f86e16995)
![A successful "Unity Game Builder" step showing the Build and the installer of the game created.](https://github.com/user-attachments/assets/a50af2e6-f582-4852-8c58-27285990b30b)

# **CI/CD Workflows**

This page explains the **Continuous Integration / Continuous Deployment (CI/CD)** setup used in this template to automatically test, build and release Unity games.

---

### 🎯 Purpose

The CI/CD system is split into **two workflows**:
1.  **Unity Game Tester** - Validates the Unity license, runs automated tests, and uploads results/coverage.
2.  **Unity Game Builder** - Runs only if tests succeed, cleans up artifacts and caches, builds the game, generates an installer, and creates a Github release.

This ensures:
- ✅ Only games that **pass tests** are built and released.
- ✅ Repository size is controlled via cleanup steps.
- ✅ Releases are fully automated (ZIP + installer).

---

### 📂 Workflow File

- **Tester:**
```bash
.github/workflows/game-tester.yaml
```

- **Builder:**
```bash
.github/workflows/game-builder.yaml
```

---

### ⚙️ Trigger Conditions

**Unity Game Tester**
- Runs automatically on:
  - Push to `main`
  - Push to branches starting with `experimental/`
  - Pull requests
- Runs manually via _Run workflow_.

**Unity Game Builder**
- Runs only when `Unity Game Tester` has **completed successfully**.

---

### 🔑 Required Secrets

Before running, the repository must have these secrets set in **Settings → Secrets and variables → Actions:**

| **Secret** | **Description** |
|------------|-----------------|
| `UNITY_LICENSE` | Unity license file (ULF) contents. |
| `UNITY_EMAIL` | Unity account email. |
| `UNITY_PASSWORD` | Unity account password. |
| `GITHUB_TOKEN` | Default Github token (for releases and status updates). |

**⚠ Important:**
- Keep these secrets up to date.
- The license expiration date is currently set in `stopDate` inside the workflow file.
- **If you are unsure about what values to use or how to obtain them, contact:**
  [@PharaEthan](https://github.com/PharaEthan/) | Lead Developer | [ethan.hernou@gmail.com](mailto:ethan.hernou@gmail.com)

---

### 📜 Workflow Stages

**Unity Game Tester**
**1️⃣ License Check**
- Runs on `ubuntu-latest`.
- Ensures the license exists and has not expired (`stopDate`).

**2️⃣ Run Unity Tests**
- Runs on `windows-latest`.
- Uses `game-ci/unity-test-runner`
- Outputs:
  - **Test Results** - Stored as artifact.
  - **Coverage Reports** - Stored as artifact.

---

**Unity Game Builder**
**1️⃣ Cleanup Artifacts**
- Removes old artifacts (keeps the latest only).

**2️⃣ Cleanup Unity Cache**
- Removes old Unity Library caches (keeps the latest).

**3️⃣ Build Game**
- Runs on `windows-latest`.
- Uses `game-ci/unity-builder`.
- Builds `StandaloneWindows64` by default (extendable to OSX, Linux, WebGL, Android, etc.).
- Output:
```bash
build/StandaloneWindows64
```

**4️⃣ Upload Build Artifacts**
- Stores build output as `Build-StandaloneWindows64`.

**5️⃣ Create Installer**
- Downloads the build artifact.
- Uses **Inno Setup** (`template-game.iss`) to generate installer:
```bash
build/Installer/template-game.exe
```
- Uploads installer artifact.

**6️⃣ Release Generation**
- Extracts version number from commit message (`release-x.y.z`).
- Downloads build + installer artifacts.
- Packages the build into `Release.zip`.
- Publishes Github release with:
  - `Release.zip`
  - Installer`.exe`

---

### 📥 Downloading Artifacts

To access test results, builds, or installers:
1.  Go to the **Actions** tab in the repository.
2.  Select the latest successful run of either workflow.
3.  Scroll to the **Artifacts** section.
4.  Download:
    - `Test Results` and `Coverage` (from **Tester**)
    - `Build ZIP` and `Installer` (from **Builder**)

!["Artifacts" section in the Actions run page.](https://github.com/user-attachments/assets/f2ba219c-e831-4982-8337-319e780c319f)
![Test result preview in the Actions run page.](https://github.com/user-attachments/assets/610870cd-4a66-44d0-b05d-5b34537c6f7a)

---

### 🛠 Customization

- **Unity version** → Change `unityVersion` in both workflows.
- **Docker image (for tests)** → Update `dockerImage` in `game-tester.yaml` to match your Unity version (source: [docker unity-ci](https://hub.docker.com/r/unityci/editor/tags)).
- **Project path** → Change `projectPath` to your Unity project folder (automatically changed when using `rename.ps1` renaming project script).
- **License expiration** → Update `stopDate` in `game-tester.yaml` after renewing your Unity license.
- **Target platforms** → Add more under the `matrix` section in both workflows.

---

### 📌 Notes

- If tests fail, **build will not run**.
- Releases require commit message like:
```bash
release-1.0.5
```
- Only the most recent artifacts and caches are kept to save space.
- Unity environment must stay aligned with OMGG's dev machines.

---

### 📞 Need Help?

If you encounter any issues with this CI/CD setup, **do not hesitate to contact:**
- [@PharaEthan](https://github.com/PharaEthan/) | Lead Developer | [ethan.hernou@gmail.com](mailto:ethan.hernou@gmail.com)