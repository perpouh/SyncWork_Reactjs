```
docker build -t reactapp . 
docker run --name reactapp -it -p 5173:5173 -v ./react:/app reactapp
docker start reactapp
```
