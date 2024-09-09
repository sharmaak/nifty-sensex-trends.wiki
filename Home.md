# How to setup pyenv

## Linux

Install required packages
```bash
sudo apt-get install build-essential zlib1g-dev python-tk python3-tk tk-dev libffi-dev libssl-dev libbz2-dev libreadline-dev libsqlite3-dev liblzma-dev libncurses-dev 
```

Next, inside your python project directory:
```bash
# https://stackoverflow.com/questions/77550543/ubuntu-22-04-2-command-pyenv-not-found
curl https://pyenv.run | bash
pyenv install 3.10.14
pyenv local 3.10.14
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Mac
```bash
brew install pyenv
pyenv install 3.9.13
~/.pyenv/versions/3.9.13/bin/python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Windows 11
```powershell
# Refer to https://github.com/pyenv-win/pyenv-win?tab=readme-ov-file#quick-start
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/pyenv-win/pyenv-win/master/pyenv-win/install-pyenv-win.ps1" -OutFile "./install-pyenv-win.ps1"; &"./install-pyenv-win.ps1"
# Restart powershell and run the following command to verify
pyenv --version
pyenv install 3.9.13
# Set local python version
pyenv local 3.9.13
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
