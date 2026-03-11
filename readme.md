docker build -t goapp -f Dockerfile .
docker build -t goapp .

//git upload
git init
git add .
git commit -m "add existing file"

git remote add origin https://github.com/gondezlink/haproxy-goapp.git
git push -u origin main