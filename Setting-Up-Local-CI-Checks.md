## Install Local WSL2 virtual Ubuntu
    a. Enable Virtualization in your Bios
    b. Open a Windows Powershell in Admin
    c. Run the command: wsl --install
    d. Let install run then restart computer
    e. Update Ubuntu, run command: sudo apt-get update
    f. Install additional dependents, run command: sudo apt-get install -y software-properties-common clang-format cppcheck luajit-5.1-dev luarocks mariadb-server-10.3 mariadb-client libmariadb-dev-compat python3-pip luarocks

## Navigate to Local LSB/ASB Server Repo and Install Requirements and luarocks and add local lua-checker
    a. Navigate and save local repo's location to a 'server' var:
cd
ln -s /mnt/INSERTLOCALREPOFILEPATH server
cd server

* This allows you to now use the command: cd server
* To goto your local anytime
    b. Install the requirements: pip install -r tools/requirements.txt
    c. Install luarocks luacheck locally: luarocks install luacheck --local

## Run CI check for lua syntax warnings / errors:
    a. Ensure you are in your server local repo: cd server
    b. Run Commands ./tools/ci/lua.sh




