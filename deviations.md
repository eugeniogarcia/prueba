# MERGE branch Name develop/EG/nmp: Moving Changes to PRODESA SANDBOX(DEVELOPER PRO)

```bash
git checkout main
git pull
git checkout develop/EG/nmp  
git pull
git merge main
```

```bash
git checkout -b "feature/EG/nmp/KP****_BRANCH_NAME"
git pull
stage all changes 
git commit -m "Added Commit Desc"
git push
```

**Wrong**, you are creating `feature/EG/nmp/KP****_BRANCH_NAME` from `develop/EG/nmp`, not from `main` as we must


## IMPORTANT NOTE

Today, when you want to deploy you functionality into dev you have this challenge

The functionality is in the `feature/EG/nmp/KP****_BRANCH_NAME` branch:

```
main -> `feature/EG/nmp/KP****_BRANCH_NAME`
```

- altough you can create a PR from `feature/EG/nmp/KP****_BRANCH_NAME` to deploy in `develop`, if there is any conflict **YOU CAN NOT FIX THE CONFLICT** in `feature/EG/nmp/KP****_BRANCH_NAME`
- at the same time only a branch with the naming `feature/EG/xxxxx` will be allowed as source for the `PR`.
- therefore you are forced to do something like this

```
main -> `feature/EG/nmp/KP****_BRANCH_NAME` -> `feature/EG/nmp/KP****_BRANCH_NAME_todev_v1` with a PR to `develop` (`feature/EG/nmp/KP****_BRANCH_NAME_todev_v1` will no longer be used)

and should any conflict be detected in this `PR`, the conflict will be fixed in `feature/EG/nmp/KP****_BRANCH_NAME_todev_v1`
```

---

# MERGE branch Name qa: Moving Changes to Qa2 SANDBOX(QA)

```bash
git checkout qa
git pull
```

```bash
git checkout -b "release/qa/EG/nmp/KP***/BRANCH_NAME"
stage all changes 
git commit -m "Added Commit Desc"
git push
```

- **Wrong**, `release/qa/EG/nmp/KP***/BRANCH_NAME` has to be created from `release/prod/EG/nmp/KP***/BRANCH_NAME`, and `release/prod/EG/nmp/KP***/BRANCH_NAME` has to be created from `feature/EG/nmp/KP****_BRANCH_NAME`
- It is not shown here, but a `PR` has to be created from `release/qa/EG/nmp/KP***/BRANCH_NAME` -> `qa`. At this point any conflict that is detected will have to be fixed in `release/qa/EG/nmp/KP***/BRANCH_NAME`
- `release/prod/EG/nmp/KP***/BRANCH_NAME` has to be created from `feature/EG/nmp/KP****_BRANCH_NAME`, and this will be done the first time anything has to be deployed to `qa`. Remember that anything that is deployed to prod has to be deployed to `qa` first

```
main -> `feature/EG/nmp/KP****_BRANCH_NAME` -> `release/prod/EG/nmp/KP***/BRANCH_NAME` -> `release/qa/EG/nmp/KP***/BRANCH_NAME_v1` -> with a PR to `qa` (`release/qa/EG/nmp/KP***/BRANCH_NAME_v1` will no longer be used)
																			   -> `release/qa/EG/nmp/KP***/BRANCH_NAME_v2` -> with a PR to `qa` (`release/qa/EG/nmp/KP***/BRANCH_NAME_v2` will no longer be used)
																			   -> `release/qa/EG/nmp/KP***/BRANCH_NAME_v3` -> with a PR to `qa` (`release/qa/EG/nmp/KP***/BRANCH_NAME_v3` will no longer be used)
```

---

# MERGE branch Name prod: Moving Changes to PROD SANDBOX(PRODUCTION)

```bash
git checkout main
git pull
git checkout -b "release/prod/EG/nmp/KP***/BRANCH_NAME"
stage all changes 
git commit -m "Added Commit Desc"
git push
```

- It is not shown here, but a `PR` has to be created from `release/prod/EG/nmp/KP***/BRANCH_NAME` -> `main`. At this point any conflict that is detected will have to be fixed in `feature/EG/nmp/KP****_BRANCH_NAME`, and from there moved to `release/qa/EG/nmp/KP***/BRANCH_NAME` and `qa`, and to `release/prod/EG/nmp/KP***/BRANCH_NAME` 


```
main -> `feature/EG/nmp/KP****_BRANCH_NAME` -> `release/prod/EG/nmp/KP***/BRANCH_NAME` -> with a PR to `main` (`release/prod/EG/nmp/KP***/BRANCH_NAME` will no longer be used)
```
