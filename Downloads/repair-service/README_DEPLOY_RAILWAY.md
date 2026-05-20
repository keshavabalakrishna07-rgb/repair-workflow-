This file explains how to push the backend to your GitHub repo and deploy on Railway.

1) Commit the new deployment files

```
git add Dockerfile .dockerignore Procfile README_DEPLOY_RAILWAY.md
git commit -m "Add Dockerfile, Procfile and deployment instructions for Railway"
```

2) Push to your GitHub repository

If you have the remote already:

```
git push origin main
```

If you need to add the remote (replace <YOUR-REMOTE-URL>):

```
git remote add origin https://github.com/keshavabalakrishna07-rgb/repair-workflow-.git
git push -u origin main
```

3) Deploy on Railway (two options)

- Web UI (recommended):
  - Go to https://railway.app and sign in.
  - Create a new Project -> Deploy from GitHub -> select `repair-workflow-` repository.
  - Railway will detect the project. For Java, it can run `mvn -DskipTests package` and the start command is `java -jar target/repair-service-0.0.1-SNAPSHOT.jar` (or use Dockerfile).
  - Add necessary environment variables (database URL, credentials) in Railway project settings.

- Railway CLI (alternative):
  - Install Railway CLI: `npm i -g railway` or follow docs.
  - Login and link the repo:

```
railway login
railway init # in repo folder
railway up
```

Notes:
- If you prefer Railway to build via Dockerfile, select Docker deployment in Railway or ensure `railway` picks Dockerfile.
- Ensure production DB credentials and any secrets are set in Railway environment variables (for example `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`).
- If the artifact name/version changes, update the `Procfile` start command accordingly.
