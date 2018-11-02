`sudo apt install npm` 하면 버전 낮은거 설치됨

아래 순서대로 실행후 logout 하고 다시 들어온다
```
sudo apt install nodejs-legacy
sudo npm cache clean -f
sudo npm install -g n
sudo n stable
```

`node -v` 로 확인