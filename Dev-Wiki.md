##SCREEN
screen : creates a new screen  
screen -ls : list of active screens  
screen -r 31844[.pts-0.office] : reattach to the screen  
screen -S screen-name : create a screen with the name  
Inside the screen:  
ctrl+a + k : kill the screen  
ctrl+a + d : detach from the screen  
ctrl+a + ? : list of commands 

##GIT
git init  
git remote add origin git@github.com:wonder-web/start.git  
git pull origin master [sudo - if the first time after init - ??]
Public key...

##NPM / NODE
npm install --save-dev gulp-postcss
npm install autoprefixer --save-dev
*FOR gulp to work:* npm install -g gulp

npm list -g --depth=0 : list all the global npm modules
sudo npm install npm -g : update npm
sudo npm cache clean -f
sudo npm install -g n
sudo n stable / sudo n 0.8.21 : update node  

if (ERR cb() never called) try (sudo npm cache clean)

##CMD / BASH
sudo rm -rf folderName : delete not empty folder
ls -a : show hidden files