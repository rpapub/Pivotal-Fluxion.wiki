## custom branching strategy.

# ✔ Branch Roles

**`shared`**

* Single source of truth for:

  * `.gitignore`
  * `mkdocs.yml`
  * custom theme (`biz/marketing/website/...`)
  * workflow (`.github/workflows/publish-docs.yml`)
* Only branch where shared files are developed.

**Phase branches (orphan):**
`plan`, `code`, `build`, `test`, `release`, `deploy`, `operate`, `monitor`

* Each contains its own `docs/` folder (phase-specific content).
* They never merge with each other.
* They never merge with `shared`.


# ✔ How updates flow

1. Make shared changes on **`shared`**
2. Commit
3. For each phase branch:

   * `git switch <branch>`
   * `git cherry-pick <shared-commit>`
   * resolve (always accept shared version for shared files)
   * push

Cherry-pick works because orphan branches do not need shared history.

# ✔ Why this works

* No branch contaminates another
* Shared assets stay consistent everywhere
* Phase branches remain fully independent
* GitHub Actions workflow lives in every phase branch but is **maintained only once** in `shared`
* MkDocs config + theme reliably propagate to all branches
* Phase docs remain isolated and deploy separately into `gh-pages/docs/<phase>/`


# ✔ Gh-pages publishing

Each phase branch has the publish workflow, which:

* Builds MkDocs with uv
* Copies output to `/gh-pages/docs/<PHASE>/`
* Commits to `gh-pages`

Result: gh-pages holds the union of all phases.

```mermaid
flowchart LR
    subgraph Branches
        SHARED["shared<br/><i>shared config, theme, workflow</i>"]
        PLAN["plan<br/><i>phase-specific docs/</i>"]
        CODE["code"]
        BUILD["build"]
        TEST["test"]
        RELEASE["release"]
        DEPLOY["deploy"]
        OPERATE["operate"]
        MONITOR["monitor"]
    end

    subgraph Remote["origin (remote)"]
        GH["gh-pages<br/><i>published static site</i>"]
    end

    %% shared → phases via cherry-pick
    SHARED -- "cherry-pick shared commits" --> PLAN
    SHARED -- "cherry-pick shared commits" --> CODE
    SHARED -- "cherry-pick shared commits" --> BUILD
    SHARED -- "cherry-pick shared commits" --> TEST
    SHARED -- "cherry-pick shared commits" --> RELEASE
    SHARED -- "cherry-pick shared commits" --> DEPLOY
    SHARED -- "cherry-pick shared commits" --> OPERATE
    SHARED -- "cherry-pick shared commits" --> MONITOR

    %% workflow in each phase branch
    PLAN -- "push\nruns publish-docs.yml" --> GH
    CODE -- "push\nruns publish-docs.yml" --> GH
    BUILD -- "push\nruns publish-docs.yml" --> GH
    TEST -- "push\nruns publish-docs.yml" --> GH
    RELEASE -- "push\nruns publish-docs.yml" --> GH
    DEPLOY -- "push\nruns publish-docs.yml" --> GH
    OPERATE -- "push\nruns publish-docs.yml" --> GH
    MONITOR -- "push\nruns publish-docs.yml" --> GH

    %% gh-pages layout
    GH --- GH_PLAN["/docs/plan/**"]
    GH --- GH_CODE["/docs/code/**"]
    GH --- GH_BUILD["/docs/build/**"]
    GH --- GH_TEST["/docs/test/**"]
    GH --- GH_RELEASE["/docs/release/**"]
    GH --- GH_DEPLOY["/docs/deploy/**"]
    GH --- GH_OPERATE["/docs/operate/**"]
    GH --- GH_MONITOR["/docs/monitor/**"]

```
