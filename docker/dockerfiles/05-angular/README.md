# Angular multi-stage Dockerfile

The training notes describe a Node build stage followed by an Nginx runtime stage. This template uses `npm ci`, which expects a committed lock file (`package-lock.json`). Verify that the Node version is compatible with your Angular version.

The Angular build output directory differs by project and builder. Inspect `angular.json` and override `ANGULAR_DIST_DIR` if needed:

```bash
docker build --build-arg ANGULAR_DIST_DIR=dist/YOUR_PROJECT/browser -t angular-app:dev -f docker/dockerfiles/05-angular/Dockerfile .
docker run --rm -p 8080:80 angular-app:dev
```
