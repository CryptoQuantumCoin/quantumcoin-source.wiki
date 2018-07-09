Welcome to the quantumcoin-source wiki!

You can compile and setup a quantumcoin daemon for Ubuntu 16.04 using the following instructions.

Update your Ubuntu machine.
$ sudo apt-get update
$ sudo apt-get upgrade

Install the dependencies to compile from source code.
$ sudo apt-get install build-essential libssl-dev libdb-dev libdb++-dev libboost-all-dev git libssl1.0.0-dbg

$ sudo apt-get install libdb-dev libdb++-dev libboost-all-dev libminiupnpc-dev libminiupnpc-dev libevent-dev libcrypto++-dev libgmp3-dev

Clone a directory for the quantumcoin source code.
$ git clone https://github.com/CryptoQuantumCoin/quantumcoin-source.git quantumcoin
$ cd quantumcoin
$ cd src

Execute the following command to compile the daemon.
$ make -f makefile.unix USE_UPNP=- 


if you got this error when compiling
g++: error: /your/Path/to/quantumcoin/src/leveldb/libmemenv.a: No such file or directory
makefile.unix:189: recipe for target 'quantumcoind' failed
make: *** [quantumcoind] Error 1

when You can fix this using the following command.

$ chmod +x /Your/path/to/Downloads/quantumcoin-source/src/leveldb/build_detect_platform

now use compile command again 
$ make -f makefile.unix USE_UPNP=- 

The compiling will take about 30 minutes depending on your system.

Your compiled daemon named quantumcoind can be found in the src folder when compiling is finished.

Now Install the daemon.
$ chmod +x quantumcoind
$ sudo mv quantumcoind /usr/bin/

Create the config file.
$ mkdir $HOME/.quantumcoin
$ nano $HOME/.quantumcoin/quantumcoin.conf

Paste the following lines in quantumcoin.conf.

rpcuser=rpc_quantumcoin
rpcpassword=324bc95d4a3e4e1058cc25135
rpcallowip=127.0.0.1
rpcport=32614
listen=1
server=1
txindex=1
daemon=1
addnode=185.205.209.252
addnode=185.203.119.133
addnode=35.236.166.181
addnode=14.102.40.248
addnode=14.102.40.242

Start your quantumcoin node with the following command.

$ quantumcoind



