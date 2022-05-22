# Table of Contents
1. [Install Local WSL2 virtual Ubuntu](## Install Local WSL2 virtual Ubuntu)
2. [Navigate to Local](## Navigate to Local LSB/ASB Server Repo and Install Requirements and luarocks and add local lua-checker)
3. [Run CI check](## Navigate to Local LSB/ASB Server Repo and Install Requirements and luarocks and add local lua-checker)


## Install Local WSL2 virtual Ubuntu
    1. Enable Virtualization in your Bios
    2. Open a Windows Powershell in Admin
    3. Run the command: wsl --install
    4. Let install run then restart computer
    5. Update Ubuntu, run command: sudo apt-get update
    6. Install additional dependents, run command: sudo apt-get install -y software-properties-common clang-format cppcheck luajit-5.1-dev luarocks mariadb-server-10.3 mariadb-client libmariadb-dev-compat python3-pip luarocks

## Navigate to Local LSB/ASB Server Repo and Install Requirements and luarocks and add local lua-checker
    1. Navigate and save local repo's location to a 'server' var: AS SHOWN BELOW
    2. Install the requirements: pip install -r tools/requirements.txt  
    3. Install luarocks luacheck locally: luarocks install luacheck --local  


Setting up server var:  
cd  
ln -s /mnt/INSERTLOCALREPOFILEPATH server  
cd server  

* This allows you to now use the command: **cd server** | To Navigate to your local repo at any time.



## Run CI check for lua syntax warnings / errors:
    1. Ensure you are in your server local repo: cd server
    2. Run Commands ./tools/ci/lua.sh




