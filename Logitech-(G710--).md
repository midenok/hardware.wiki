#### G710+ Keyboard installation on Linux

1. Compile and install [Wattos driver](https://github.com/Wattos/logitech-g710-linux-driver) or [newer fork](https://github.com/boombatower/logitech-g710-linux-driver)
2. Install `misc/90-logitech-g710-plus.rules` as suggested in [`README.md`](https://github.com/Wattos/logitech-g710-linux-driver/blob/master/README):

    ```
    sudo cp misc/90-logitech-g710-plus.rules /etc/udev/rules.
    ```
3. Install `.Xmodmap` into `$HOME`, modify it as you want.
4. Refer to [xbindkeys & xdotool setup](https://github.com/midenok/stuff-linux/wiki/Map-XF86Launch4-to-Alt-F1)
