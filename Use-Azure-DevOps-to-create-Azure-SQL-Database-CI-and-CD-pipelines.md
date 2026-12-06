
# Use Azure DevOps to create Azure SQL Database CI and CD pipelines

## Create Azure SQL Database CI pipeline

The **AzureSQLDatabase-CI** pipeline in Azure DevOps (`nguyenvietbao2902/project2902`) is a Classic Build Pipeline that pulls source code from the `AzureSQLDatabase` repository, compiles the `AzureSQLDatabase.sln` solution to produce SQL database build outputs (such as a `.dacpac` file), and publishes those outputs as an artifact for downstream release deployment.

### 1. Pipeline Overview & Run History

* **Pipeline & Repository:** Named `AzureSQLDatabase-CI` in project `project2902`, pulling from the `AzureSQLDatabase` Azure Repos Git repository with `master` set as the default branch for manual and scheduled builds.
* **Checkout Configuration:** Uses `Clean: false`, `Tag sources: Never`, `Report build status` enabled, `Sync tags` enabled, and `Shallow fetch` enabled with a depth of `1`.
* **Run History:** Runs #8 and #9 were manually triggered by `BN` on `master` (on Mar 15, 2025, taking `1m 21s` and `1m 3s`, respectively) and both succeeded.

### 2. Agent Job Configuration (`Agent job 1`)

* **Agent Pool & Specification:** Runs on the Microsoft-hosted `Azure Pipelines` pool using `windows-latest`, with no pipeline parameters defined.
* **Demands:** Requires `msbuild` (`exists`) and `visualstudio` (`exists`) on the agent.
* **Execution Plan & Options:** Sets parallelism to `None`, timeout and job cancel timeout to `0` (defaulting to standard limits), no dependencies, `Allow scripts to access the OAuth token` unchecked, and runs only when previous jobs succeed.

### 3. Build, Stage, and Publish Tasks

* **Build solution `AzureSQLDatabase.sln` (`VSBuild@1`):** Uses task version `1.*` to compile `AzureSQLDatabase.sln` with Visual Studio Version set to `Latest` and default MSBuild arguments/platform settings.
* **Copy Files to: `$(Build.ArtifactStagingDirectory)` (`CopyFiles@2`):** Uses task version `2.*` to copy files matching `**\bin\**` from `$(System.DefaultWorkingDirectory)` into `$(Build.ArtifactStagingDirectory)`, preserving relative subfolder structure under `bin`.
* **Publish Artifact: `AzureSQLDatabase` (`PublishBuildArtifacts@1`):** Uses task version `1.*` to publish `$(Build.ArtifactStagingDirectory)` as an artifact named `AzureSQLDatabase` to `Azure Pipelines` (with no task-level max size cap set).
