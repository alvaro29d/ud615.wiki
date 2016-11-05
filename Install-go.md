wget https://storage.googleapis.com/golang/go1.6.2.linux-amd64.tar.gz

sudo rm -rf /usr/local/go

sudo tar -C /usr/local -xzf go1.6.2.linux-amd64.tar.gz

echo "export GOPATH=~/go" >> ~/.bashrc

source ~/.bashrc

Get the code:

mkdir -p $GOPATH/src/github.com/udacity

cd $GOPATH/src/github.com/udacity

git clone https://github.com/udacity/ud615

Get ready for the next lesson

cd ud615/app