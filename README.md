# WebVM-Launcher
WebVM Launcher opens an Android server when you type or paste this command into a codespace terminal

# 1. Access your cloud Ubuntu Linux server via SSH terminal
sudo apt update
sudo apt install qemu-kvm android-sdk docker-compose nodejs npm -y

# 2. Grab the official Android Emulator Container system
git clone https://github.com/google/android-emulator-container-scripts
cd android-emulator-container-scripts

# 3. Pull an official lightweight x86 Android Image and create the container Web bridge
./create_web_container.sh -p your_username,your_password

# 4. Turn on the WebRTC service to stream Android to your browser
docker-compose -f js/docker/docker-compose-build.yaml up
