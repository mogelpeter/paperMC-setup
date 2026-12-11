# Prebuild paperMC 1.20.6 Minecraft server

[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-4a5568?style=flat-square)](#)
[![Status](https://img.shields.io/badge/status-stable-b7791f?style=flat-square)](#)
[![Written in](https://img.shields.io/badge/written%20in-Shell%20%2B%20Python-b7791f?style=flat-square)](#)
[![Discord](https://img.shields.io/badge/Discord-join%20the%20server-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/Vb48qwrg9B)
[![Discord user](https://img.shields.io/badge/Discord-%40mogelpeter-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/Vb48qwrg9B)

![Discord](https://dcbadge.limes.pink/api/shield/741265873779818566?compact=true)

## Important Files for installation on both OS are found in this folder:

- "paperMC-setup\install-scripts"

---

## Windows Installation Guide

1. Open `Powershell.exe` and run:
    ```sh
    .\windows-setup.ps1
    ```
2. Restart your PC.
3. Open `cmd.exe`.
4. Navigate to the server folder (make sure it is on the Desktop):
    ```sh
    cd "C:\Users\XXX\Desktop\paperMC"
    ```
5. Run the Python script:
    ```sh
    python windows.py
    ```
    If the regular Python command does not work, try:
    ```sh
    python3 windows.py
    ```

---

*Note: In step 4, ensure that the folder with the server is indeed on the Desktop.*

---

Windows.py GUI:

![python_uigZmsZxJW](https://github.com/user-attachments/assets/47c033e7-5e4e-4cf3-bdee-e280f1933cc2)

---


# Linux Installation Guide + How to install Ubuntu on Windows 

## Install Windows Linux Subsystem + Ubuntu 22.04 on your Windows PC:

1. Open `Powershell.exe` and enter:
    ```sh
    .\install_wsl-step1.ps1
    ```
2. You will likely need to restart your PC after step 1. Continue with the file from step 3.
3. Open `Powershell.exe` and enter:
    ```sh
    .\install_wsl-step2.ps1
    ```

---

## Install everything needed on the Ubuntu installation:

1. Make the install script executable:
    ```sh
    chmod +x install.sh
    ```
2. Run the install script:
    ```sh
    ./install.sh

    ```
3. Run the Python script:
    ```sh
    python3 linux.py
    ```

---

## Additional Information

Geyser-Spigot is already set up with floodgate, ViaVersion, and ViaBackwards, allowing for cross-version joining.
