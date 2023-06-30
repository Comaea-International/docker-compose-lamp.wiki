Once you are connected via VPN, SSH into the mobi server
```
ssh comaeaweb@10.10.10.83
```

Once connected to the server, execute these commands. This should run a script that updates everything.
```
cd docker
sh -v scripts/git/int/3-update-all.sh
```

If needed, you will have to restart docker to install missing packages.
```
sudo su
docker compose restart
```