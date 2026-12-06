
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

## Create Azure SQL Database CD pipeline

The **AzureSQLDatabase-CD** pipeline in Azure DevOps (`nguyenvietbao2902/project2902`) is a Classic Release Pipeline that consumes the build artifact published by `AzureSQLDatabase-CI` and deploys the compiled `AzureSQLDatabase.dacpac` file sequentially into the `DEV` and `TEST` Azure SQL databases.

### 1. Pipeline Overview, Artifacts & Stage Flow

* **Artifact Source:** Linked to project `project2902` and build pipeline `AzureSQLDatabase-CI` (default version `Latest`, source alias `_AzureSQLDatabase-CI`), consuming the `AzureSQLDatabase` artifact with `Schedule not set`.
* **Stages:** Organized into two stages—`DEV` (owned by `Bao Nguyen`) followed by `TEST`—each configured with `1 job, 1 task`.
* **Release History:** Three releases (`Release-1`, `Release-2`, and `Release-3`) were created by `BN` on `3/15/2025` against `master` from builds `#8` and `#9`, with `Release-3` succeeding in both `DEV` and `TEST`.
* **Validation Warnings:** A `! Tasks` warning appears at the pipeline level, and `! Some settings need attention` is shown on the `TEST` stage's **Agent job**.

### 2. Job & Deployment Task Configuration (`DEV` & `TEST`)

* **Agent Job Settings:** Runs on the `Azure Pipelines` pool using `windows-latest` with a `sqlpackage` (`exists`) demand, `None` parallelism, timeout set to `0` (standard default), job cancel timeout set to `1` minute, artifact download set to `_AzureSQLDatabase-CI` (`Latest`, `Selected all artifacts`), and runs only when previous jobs succeed.
* **Deployment Task (`SqlAzureDacpacDeployment@1`):** Each stage runs an `Azure SQL Database deployment` task (`Azure SQL DacpacTask`, task version `1.*`) using `Azure Resource Manager` (`Azure subscription 1 (6cb6bca2-bf6d-4cd2-b720-bdb1592bc5c5)`), `SQL Server Authentication` (`serveradmin2902` with password `Abc@1234`), `SQL DACPAC File` deploy type, `Publish` action, and DACPAC path `$(System.DefaultWorkingDirectory)/_AzureSQLDatabase-CI/AzureSQLDatabase/AzureSQLDatabase/bin/Debug/AzureSQLDatabase.dacpac` (with `Publish Profile` and `Additional SqlPackage.exe Arguments` left blank).
* **Environment Target Difference:** Both stages target `azureserver2902.database.windows.net`, while `DEV` deploys to `azuredatabase2902-dev` and `TEST` deploys to `azuredatabase2902-test`.

