1. Ensure all tasks are complete
2. Update Changelog
3. Update version number for backup Docker image in `deploy.yml`
4. Locally build (`npm run serve`) and test - ensure no errors and successful compilation
5. Locally run docker image (`docker-compose up`) and test - ensure no errors and successful compilation
5. Create a PR and carry out self code-review
6. Once satisfied with code implementation, merge that bad boy!
7. Monitor GitHub Actions pipeline
8. While monitoring the Docker push job in the pipelines, ensure Docker image is pushed to registry in DockerHub
9. Once pipeline is complete, create a new tag with version number specified in the Changelog