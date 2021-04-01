Run: 
chmod +x install.sh
sudo ./install.sh

cd chouchdb_example
chmod +x buildimages.sh
sudo ./buildimages.sh

Example call for warmup = 5sec recording = 300sec isexploit = 1 fullchain = 0

sudo $(which python3.7) main.py 5 300 1 0