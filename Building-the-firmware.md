If you need to modify the silakka54 firmware or prefer to build it yourself, you will first need to install the QMK and Vial-QMK environment on your computer.

## Setting Up Your QMK/Vial Environment

First, install QMK. Instructions for different operating systems can be found here: [Setting Up Your QMK Environment
](https://docs.qmk.fm/newbs_getting_started)

After installing the QMK environment and making sure that it works, install the Vial. Instructions can be found at the end of the page: [Vial docs](https://get.vial.today/manual/first-use.html). If everything is installed correctly, you can build the firmware inside the vial-qmk directory using the command `make silakka54:vial`

That will build a uf2 file that you can upload to the silakka54, instructions for uploading the firmware can be found [here](https://squalius-cephalus.github.io/silakka54/firmware.html).

## Building the latest silakka54 firmware

Sometimes the Vial-QMK repository does not have the latest silakka54 files. Latest files can be downloaded from the [silakka54 repository](https://github.com/Squalius-cephalus/silakka54). You can replace files in `vial-qmk/keyboars/silakka54` directory from `silakka54/firmware` directory.

## Building firmware for right side

If you want to make firmware for the right side, add `#define MASTER_RIGHT` to the `keyboards/silakka54/config.h`. Build the firmware, comment the line and now you can compile firmware for the left side. If you upload the same uf2 file to both sides, the keyboard will be mirrored if the USB-C is connected to the wrong side.
