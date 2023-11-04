## Tutorial - Install masternode on Ubuntu Server 22.04
Install a masternode for your coin on Ubuntu Server 22.04 with the following tutorial.

Open your Windows wallet.

Go to Tools -> Debug console.

Type the following RPC command, to create private key for your masternode:

### createmasternodekey

Example output

75eqvNfaEfkd3YTwQ3hMwyxL2BgNSrqHDgWc6jbUh4Gdtnro2Wo

Type the following RPC command, to create an address for the masternode amount fee:

### getaccountaddress "MN1"

Example output

TRPLV4dXmEFMSgXg2Xu6skN9pmw8TAo4N5

Go back to your wallet overview

Press on the toolbar button "Send".

Enter the address from the RPC command “getaccountaddress "MN1"” behind the text "Pay To:". (Example: TRPLV4dXmEFMSgXg2Xu6skN9pmw8TAo4N5)

Enter the following amount of coins behind the text "Amount:": 50000

Press on the button "Send".

Wait until the transaction is confirmed by 20 blocks.

Go back to the console of your wallet.

Identify the transaction with the following RPC command:

### getmasternodeoutputs

Example output

{
 "fdab9dff1ff9caf5d291905ad43b9f7d69775189d4d22cb085d7fedd94ea1c6a": "0"
}

Go to Tools -> Open Masternode Configuration File.

Paste the following text into notepad.

### MN1 203.0.113.53:26622 75eqvNfaEfkd3YTwQ3hMwyxL2BgNSrqHDgWc6jbUh4Gdtnro2Wo 06e38868bb8f9958e34d5155437d009b72dff33fc28874c87fd42e51c0f74fdb 0

MN1 - Alias for your masternode.

203.0.113.53 - External IPv4 address of your VPS.

75eqvNfaEfkd3YTwQ3hMwyxL2BgNSrqHDgWc6jbUh4Gdtnro2Wo - Private masternode key from the RPC command “createmasternodekey”.

06e38868bb8f9958e34d5155437d009b72dff33fc28874c87fd42e51c0f74fdb - Transaction hash from the RPC command “getmasternodeoutputs”.

0 - Single digit from the RPC command “masternode outputs”.

Save and close notepad.

Close your wallet.

Open [putty](https://the.earth.li/~sgtatham/putty/latest/w64/putty.exe) and connect using SSH with your Ubuntu server.

Update your Ubuntu server with the following command:

### sudo apt-get update && sudo apt-get upgrade -y

Install the required dependencies with the following command:

### sudo apt-get install build-essential cmake libminiupnpc-dev libevent-dev libzmq3-dev unzip -y

Download Boost with the following command:

### wget https://boostorg.jfrog.io/artifactory/main/release/1.65.1/source/boost_1_65_1.tar.gz

Extract the tar file with the following command:

### tar -xzvf boost_1_65_1.tar.gz

Install Boost with the following commands:

### cd boost_1_65_1
### ./bootstrap.sh --prefix=/usr/local
### ./b2
### sudo ./b2 install

Type the following command to open your home directory:

### cd $HOME

Download Berkeley DB with the following command:

### wget http://download.oracle.com/berkeley-db/db-4.8.30.zip

Unzip file with the following command:

### unzip db-4.8.30.zip

Install Berkeley DB with the following commands:

### cd db-4.8.30
### sed -i 's/__atomic_compare_exchange/__atomic_compare_exchange_db/g' dbinc/atomic.h
### cd build_unix/
### ../dist/configure --prefix=/usr/local --enable-cxx
### make
### sudo make install
### export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/usr/local/lib"

Type the following command to open your home directory:

### cd $HOME

Download OpenSSL with the following command:

### wget https://www.openssl.org/source/openssl-1.1.1t.tar.gz

Extract the tar file with the following command:

### tar -xzvf openssl-1.1.1t.tar.gz

Install OpenSSL with the following commands:

### cd openssl-1.1.1t
### ./config
### make
### sudo make install

Create symlinks with the following commands:

### cd /usr/lib/x86_64-linux-gnu
### sudo ln -s libminiupnpc.so /usr/lib/x86_64-linux-gnu/libminiupnpc.so.10
### sudo ln -s libevent_pthreads.so /usr/lib/x86_64-linux-gnu/libevent_pthreads-2.1.so.6
### sudo ln -s libevent.so /usr/lib/x86_64-linux-gnu/libevent-2.1.so.6

Type the following command to open your home directory:

### cd $HOME

Download the Linux daemon for your wallet with the following command:

### wget "https://github.com/jonK341/MasterNoder/releases/download/masternoder/masternoder-daemon-linux.tar.gz" -O masternoder-daemon-linux.tar.gz

Extract the tar file with the following command:

### tar -xzvf masternoder-daemon-linux.tar.gz

Download the Linux tools for your wallet with the following command:

### wget "https://github.com/jonK341/MasterNoder/releases/download/v1.1.0.0/Masternoder-Linux.tar.gz" -O masternoder-linux.tar.gz

Extract the tar file with the following command:

### tar -xzvf masternoder-qt-linux.tar.gz

Type the following command to install the daemon and tools for your wallet:

### sudo mv masternoderd masternoder-cli masternoder-tx /usr/bin/

Create the data directory for your coin with the following command:

### mkdir $HOME/.masternoder

Open nano.

### nano $HOME/.masternoder/masternoder.conf -t

Paste the following into nano.

### rpcuser=rpc_masternoder
### rpcpassword=dR2oBQ3K1zYMZQtJFZeAerhWxaJ5Lqeq9J2
### rpcallowip=127.0.0.1
### listen=1
### server=1
### daemon=1
### staking=0
### maxconnections=64
### masternode=1
### masternodeprivkey=0acbf6f183d0c9b794b9bc0dba25f8a1a1eca21aa4f2e4a86ecd3120a59efb35
### externalip=203.0.113.53
### addnode=203.0.113.53:26622
### addnode=136.144.171.201:26622
### addnode=157.97.171.169:26622
### addnode=13.51.109.245:26622
### addnode=45.77.153.55:26622
### addnode=108.61.149.178:26622
### addnode=45.77.106.152:26622
### addnode=45.63.11.13:26622
### addnode=95.179.168.131:26622
### addnode=109.59.217.13:26622
### addnode=70.34.219.129:26622
### addnode=76.64.78.195:26622
### addnode=81.28.4.89:26622
### addnode=109.58.183.71:26622
### addnode=140.82.36.107:26622
### addnode=[2001:19f0:c:115b:5400:4ff:fe27:6cc5]:26622
### addnode=[2a01:7c8:aaca:135:5054:ff:fe67:3638]:26622
### addnode=38.242.200.177:45810
### addnode=204.101.161.32:49742
### addnode=206.0.20.176:55148
### addnode=209.145.50.165:34218
### addnode=84.213.85.151:52717
### addnode=104.32.14.101:49820
### addnode=109.56.161.160:50086
### addnode=5.11.65.223:27054
### addnode=84.213.85.151:54875
### addnode=135.181.216.88:57986
### addnode=213.149.16.81:31732
### addnode=213.149.17.244:1273
### addnode=5.11.72.253:1270
### addnode=45.77.153.55:26622

203.0.113.53 - External IPv4 address of your VPS.

0acbf6f183d0c9b794b9bc0dba25f8a1a1eca21aa4f2e4a86ecd3120a59efb35 - Private masternode key from the RPC command “createmasternodekey”.

Save the file with the keyboard shortcut ctrl + x.

Type the following command to start your daemon:

### masternoderd

Open your Windows wallet.

Go to Tools -> Debug console.

Type the following RPC command, to start your masternode:

### startmasternode alias false MN1