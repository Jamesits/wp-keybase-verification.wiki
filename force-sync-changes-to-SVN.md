```shell
git svn clone https://plugins.svn.wordpress.org/wp-keybase-verification/
wget https://github.com/Jamesits/wp-keybase-verification/archive/master.zip
rm -rf wp-keybase-verification/trunk/*
mv wp-keybase-verification-master/* wp-keybase-verification/trunk/
cd wp-keybase-verification
git add .
git commit -m "changes"
git svn dcommit --username Jamesits
```