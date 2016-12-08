# MAINTAINERS ONLY
Make sure you have the appropriate permissions on your pip account. If you don't file an issue and @draperjames or @zbarge will get back to you.

## Update the version number
Make sure the version number has been altered accordingly. 
```
major.minor.patch 
```
- Major version numbers change whenever there is some significant change being introduced. For example, a large or potentially backward-incompatible change to a software package.
- Minor version numbers change when a new, minor feature is introduced or when a set of smaller features is rolled out.
- Patch numbers change when a new build of the software is released to customers. This is normally for small bug-fixes or the like.

Derived from this [stackoverflow question](http://stackoverflow.com/questions/3826580/what-rules-does-software-version-numbering-follow)

# Upload to pip

## Using [twine](https://github.com/pypa/twine)

1. Open the command prompt and cd to your build directory.    
2. Create your distribution.    
```
python setup.py sdist bdist_wheel
```    
3. Upload packages   
```
twine upload dist/*
```
You'll be prompted for you credentials. Enter them and then your done!   
You should delete the files created by twine if you expect to run twine again. It gets all pissy when you have a couple different version of the same package in the `dist` directory. All of the files have been marked in the .gitignore file so you won't have to worry about pushing them.

# With travis.ci
We can also automate the deployment to PIP with [travis](https://docs.travis-ci.com/user/deployment/pypi/). I(@draperjames) will try to implement this later one.