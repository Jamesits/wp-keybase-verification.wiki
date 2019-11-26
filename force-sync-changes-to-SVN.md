```shell
git svn clone https://plugins.svn.wordpress.org/wp-keybase-verification/
wget https://github.com/Jamesits/wp-keybase-verification/archive/master.zip
# unzip the zip file somewhere

rm -rf wp-keybase-verification/trunk/*
mv wp-keybase-verification-master/* wp-keybase-verification/trunk/

# also update the current version files
# https://wordpress.org/support/topic/readme-updates-dont-require-version-change/

cd wp-keybase-verification
git add .
git commit -m "changes"
git svn dcommit --username Jamesits
```