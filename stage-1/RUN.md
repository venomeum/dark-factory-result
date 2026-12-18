docker build -t exposure-service .
docker run -d -p 8000:8000 -e PORT=8000 exposure-service
