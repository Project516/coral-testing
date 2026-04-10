# Google Coral testing

testing repo for using the google coral USB Accelerator.

The documentation is located [here](https://www.coral.ai/docs/accelerator/get-started/). Note that the documentation is old and has not been updated in years

## Requirements

You need Python 3.9 to use the Google Coral libraries for the USB Accelerator. Python 3.9 is end of support, so you have to [download the installer](https://www.python.org/downloads/release/python-3913/) for 3.9.13 (later bug fix versions are distributed as the source tarball only.) 

## Usage

A Dockerfile has been provided for quick setup. Run `docker build -t coral-debian .` to build the Dockerfile.

## Windows

Make sure to have WSL2 installed. Go with Ubuntu if you don't have a preference.
Run `winget install --id=dorssel.usbipd-win` in Administrator Terminal.
Run `usbipd list` (with the google coral plugged in) and find the device id (like `1-3`).
Run `usbipd unbind --busid 1-3`, `usbipd bind --busid 1-3 --force`, `usbipd attach --wsl --busid 1-3`
Then run `docker run -it --rm --device /dev/bus/usb:/dev/bus/usb coral-debian /bin/bash` in WSL.