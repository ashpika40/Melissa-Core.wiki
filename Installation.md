#### For Linux Systems
Install `git` and `espeak` using your distribution's package manager or build them from their binary files. Follow the same steps as OS X's installation system. To play music, you will have to install [mpg123](http://www.mpg123.de) and/or [sox](http://sox.sourceforge.net/).
```
sudo apt-get install gcc automake autoconf libtool bison swig python-dev libpulse-dev
sudo apt-get install espeak
sudo apt-get install multimedia-jack
git clone https://github.com/Melissa-AI/Melissa-Core.git
cd Melissa-Core
pip install -r requirements.txt
cd melissa
cp data/memory.db.default data/memory.db
cd ..
FLASK_APP=melissa/__main__.py flask run
```
