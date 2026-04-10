# Dockerfile

## Usage

A Dockerfile has been provided for quick setup. Run `docker build -t coral-debian .` to build the Dockerfile.

## Windows

Make sure to have WSL2 installed. Go with Ubuntu if you don't have a preference.
Run `winget install --id=dorssel.usbipd-win` in Administrator Terminal.
Run `usbipd list` (with the google coral plugged in) and find the device id (like `1-3`).
Run `usbipd unbind --busid 1-3`, `usbipd bind --busid 1-3 --force`, `usbipd attach --wsl --busid 1-3`
Then run `docker run -it --rm --device /dev/bus/usb:/dev/bus/usb coral-debian /bin/bash` in WSL.