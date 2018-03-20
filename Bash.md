* How to copy a file from the production environment to a file locally

````sh
> scp ubuntu@x.x.x.x:file.tar.gz .
````

* Comparing content of files within a directory 
````sh
find \api/lib -name *.js | awk '{ printf("Processing %s\n", $1); system("diff " $1 " ../dir.prod/" $1 );}'
````

* Comparing multiple directories from two path
````sh
find api/lib -name "*.js" -not -path "api/node_modules" | 
awk '{ printf("Processing %s\n", $1); system("diff " $1 " ../dir.prod/" $1 );}'

ls -1 api/Makefile api/package.json api/Dockerfile | 
awk '{ printf("Processing %s\n", $1); system("diff " $1 " ../dir.prod/" $1 );}'

find api-sensors/lib -name "*.js" -not -path "api/node_modules" | 
awk '{ printf("Processing %s\n", $1); system("diff " $1 " ../didr.prod/" $1 );}'

ls -1 api/Makefile api-sensors/package.json api/Dockerfile api-sensors/readme.txt api-sensors/run-local-api-dev.bsh | 
awk '{ printf("Processing %s\n", $1); system("diff " $1 " ../dir.prod/" $1 );}'
````

Adding git branch to your path:
````
.bash_profile...

# Git branch in prompt.

parse_git_branch() {

    git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'

}

#export PS1="\[`[ $? = 0 ] && X=2  || X=1; tput setaf $X`\]\[`tput sgr0`\]$PWD\[\033[32m\]\$(parse_git_branch)\[\033[00m\]\n$ "
export PS1='\[`[ $? = 0 ] && X=2  || X=1; tput setaf $X`\]\[`tput sgr0`\]$PWD\[\033[32m\]$(parse_git_branch)\[\033[00m\]\n\$ '

export PATH="$PATH";
mongod

export PATH="/usr/local/opt/tomcat@7/bin:$PATH"

Find the process using port 8081
mac> lsof -i :8081

````



