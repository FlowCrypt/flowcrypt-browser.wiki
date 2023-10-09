```shell
cd ~/git/flowcrypt-deploy && ./fc ssh-deploy-server
screen -r
./fc pull
cd ../flowcrypt-browser
nano package.json
nano extension/changelog.txt
npm install
npm run-script release-step-1
npm run-script release-step-2
# to settle err, push flowcrypt-web manually
git commit -a -m "version release " && git push
cd ../flowcrypt-web && git push && cd ../flowcrypt-deploy
./fc ansible leader
```