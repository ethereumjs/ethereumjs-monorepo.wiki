# Pre-reqs
- A Linux machine with Docker installed and configured correctly.

# Setup
* First:
```
git clone clone https://github.com/jwasinger/evmlab && git checkout ethereumjs-multi-trace
pipenv --three
pipenv shell
pip install -r requirements.txt
pip install ethereum
python setup.py install
```
* Install desired docker images for the clients you want to compare (see `evmlab/containers/buildandpushall.sh`). 
* Modify `statetests.ini` to use the clients you chose.  

# Usage
```
python trace_statetests.py
```