#### G710+ Keyboard installation on Linux

1. Compile and install [Wattos driver](https://github.com/Wattos/logitech-g710-linux-driver)
2. Install `misc/90-logitech-g710-plus.rules` as suggested in [`README.md`](https://github.com/Wattos/logitech-g710-linux-driver/blob/master/README):

    ```
    sudo cp misc/90-logitech-g710-plus.rules /etc/udev/rules.
    ```
3. Install `.Xmodmap` into `$HOME`, modify it as you want.
