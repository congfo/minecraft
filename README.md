#!/bin/bash

ZIP_URL="https://www.mediafire.com/file/8869vgtb893krfj/Bedrock.zip/file"
ZIP_FILE="Bedrock.zip"
TEMP_DIR="bedrock_temp"

# Install tools
sudo apt update
sudo apt install -y unzip wget rclone

# Download the zip
echo "Downloading Bedrock.zip..."
wget -O "$ZIP_FILE" "$ZIP_URL"

# Unzip to temporary folder
mkdir -p "$TEMP_DIR"
echo "Unzipping..."
unzip -o "$ZIP_FILE" -d "$TEMP_DIR"

# Ensure server worlds folder exists
mkdir -p worlds

# Copy only the world folder
if [ -d "$TEMP_DIR/worlds/Bedrock" ]; then
    echo "Copying Bedrock world..."
    cp -r "$TEMP_DIR/worlds/Bedrock" ./worlds/
else
    echo "Error: Bedrock world folder not found!"
    exit 1
fi

echo "Checking if Google Drive already has a world..."

# Check if Google Drive world exists
if rclone ls gdrive:/MinecraftWorlds/Bedrock >/dev/null 2>&1; then
    echo "World exists in Google Drive. Downloading..."
    rclone copy gdrive:/MinecraftWorlds/Bedrock ./worlds/Bedrock -P
else
    echo "No world found in Google Drive. Creating it..."
    rclone copy ./worlds/Bedrock gdrive:/MinecraftWorlds/Bedrock -P
fi

echo "Syncing updated world to Google Drive..."
rclone copy ./worlds/Bedrock gdrive:/MinecraftWorlds/Bedrock -P

# Cleanup
rm -rf "$TEMP_DIR" "$ZIP_FILE"

echo "Done!"
curl -SsL https://playit-cloud.github.io/ppa/key.gpg | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/playit.gpg >/dev/null
echo "deb [signed-by=/etc/apt/trusted.gpg.d/playit.gpg] https://playit-cloud.github.io/ppa/data ./" | sudo tee /etc/apt/sources.list.d/playit-cloud.list
sudo apt update
sudo apt install playit
playit
