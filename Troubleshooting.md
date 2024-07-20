#### Troubleshooting Guide

##### Common Issues and Solutions

1. **Flask Application Not Starting**
   - **Symptom**: Running `python app.py` or `python main.py` results in an error.
   - **Solution**:
     - Ensure Flask is installed: `pip install Flask`.
     - Check if the virtual environment is activated.
     - Verify there are no syntax errors in `app.py` or `main.py`.

2. **Docker Build Failing**
   - **Symptom**: Error during `docker build -t flask-example .`.
   - **Solution**:
     - Ensure the `Dockerfile` syntax is correct.
     - Check the Docker daemon is running.
     - Verify `requirements.txt` is present and accessible.

3. **Flask Application Not Accessible in Docker**
   - **Symptom**: Application not reachable after running `docker run -p 4000:80 flask-example`.
   - **Solution**:
     - Ensure the correct port mapping: `-p 4000:80`.
     - Confirm Flask is running on host `0.0.0.0`.
     - Check Docker logs for errors: `docker logs <container_id>`.

4. **Webhook Not Triggering**
   - **Symptom**: GitHub webhook events not reaching Flask application.
   - **Solution**:
     - Verify the webhook URL is correctly configured in GitHub.
     - Check Flask logs for incoming webhook requests.
     - Ensure the server running Flask is accessible from GitHub.

5. **Deployment Issues**
   - **Symptom**: Automated deployment not working.
   - **Solution**:
     - Check GitHub Actions logs for errors.
     - Ensure CI/CD pipeline is correctly configured.
     - Verify Docker image builds and runs correctly locally.

6. **Resource Cleanup Not Working**
   - **Symptom**: Resources not cleaned up after PR closure.
   - **Solution**:
     - Check if the `/cleanup` endpoint is correctly handling PR closure events.
     - Verify webhook configuration for PR closure.
     - Inspect Flask application logs for errors during cleanup.

##### Logs and Monitoring

1. **Flask Logs**
   - Use `print()` statements or Flask’s built-in logging to debug issues.
   - Check logs for any incoming requests or errors.

2. **Docker Logs**
   - Inspect container logs: `docker logs <container_id>`.
   - Use `docker-compose logs` if using Docker Compose.

