# Afzal Web App (Docker image)

This is an original, small static web page branded as **Afzal's DevOps Lab**. It uses an original image built from this repository rather than a prebuilt training application image. Nginx serves the page at `/java-web-app/` to keep the URL path familiar from the earlier lab exercise.

## 1. Build the image

Run from this directory:

```bash
docker build -t afzal-webapp:1.0.0 .
```

## 2. Test locally with Docker

```bash
docker run --rm -d --name afzal-webapp-test -p 8080:80 afzal-webapp:1.0.0
```

Open:

```text
http://localhost:8080/java-web-app/
```

Check the container and logs:

```bash
docker ps
docker logs afzal-webapp-test
```

Stop the test container:

```bash
docker stop afzal-webapp-test
```

## 3. Push to your own Docker Hub account

Create a public Docker Hub repository named `afzal-webapp` first. Then replace `YOUR_DOCKERHUB_USERNAME` with your actual Docker Hub username:

```bash
docker login
docker tag afzal-webapp:1.0.0 YOUR_DOCKERHUB_USERNAME/afzal-webapp:1.0.0
docker push YOUR_DOCKERHUB_USERNAME/afzal-webapp:1.0.0
```

Do not put your Docker Hub password or access token in this repository. `docker login` prompts for credentials securely.

## 4. Deploy to the Kubernetes lab

See `kubernetes/12-afzal-webapp/README.md`. Update the image reference in `deployment.yaml` to your actual Docker Hub username before applying it.

The supplied Kubernetes Service uses NodePort `30080`, not the existing training app's `30070`, so the two examples can be tested side by side. Check for a port conflict before deployment.
