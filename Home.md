Welcome to the inverstinfo wiki!

--------------------
git add -u

git commit -m "first commit"

git push -u origin master

--------------------


可以先清除本地文件夹下的git文件，然后在重新初始化新建的git仓库

//删除文件夹下的所有 .git 文件
    find . -name ".git" | xargs rm -Rf
接着add，commit等操作即可



echo "# inverstinfo" >> README.md

git init

git add README.md

git commit -m "first commit"

git remote add origin https://github.com/williamjie/inverstinfo.git

git push -u origin master

