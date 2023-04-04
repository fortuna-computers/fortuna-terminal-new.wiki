# Client library

Instead of sending bytes to the terminal, a client library can be used to automate this process. The library is available in the directory [client-lib](https://github.com/andrenho/fortuna-terminal/tree/master/client-lib).

This is an example program. `write_callback` and `read_callback` need to be provided by the user.

```c
#include <ftclient.h>

int main()
{
    FTClient ft;
    ftclient_init(&ft, write_callback, read_callback, NULL, NULL, FT_RECOMMENDED_BUFSZ);

    ft_print(&ft, "Hello world!");
    ft_mouse_enable(&ft, true);

    while (true) {
        FT_Event e;
        while (ft_poll_event(&ft, &e)) {
            switch (e.type) {
                case FTE_KEY_PRESS:
                    printf("%c", e.key);
                    break;
                case FTE_MOUSE_PRESS:
                    printf("%d %d %d\n", e.mouse.button, e.mouse.pos_x, e.mouse.pos_y);
                    break;
            }
        }
    }

    ftclient_finalize(&ft);
}
```

This list with all library functions can be found in the header file: [ftclient.h](https://github.com/andrenho/fortuna-terminal/blob/master/client-lib/ftclient.h).

To compile the example above, just compile the file along with [ftclient.c](https://github.com/andrenho/fortuna-terminal/blob/master/client-lib/ftclient.c). No additional libraries are required.

## PNG support

If PNG support is desired, the file [ftclient-png.c](https://github.com/andrenho/fortuna-terminal/blob/master/client-lib/ftclient-png.c) can be included in the compilation. This will provide the programmer with the ability to upload images to the terminal by loading them from a PNG file.

```c
int ft_image_load(FTClient* ft, const char* filename, char* error, size_t err_sz);
```

Since each image needs to be 16x16, the PNG image must be a multiple of 16x16. The library will generate all images required by reading the PNG, first horizontally and then vertically.

The [libpng library](http://www.libpng.org/pub/png/libpng.html) must be included in the compilation (usually by adding `-lpng`).

## TCP/IP support

If the client wants to connect to the terminal via TCP/IP, the library provides a different init function that will setup the connection and the callbacks automatically.

```c
int ftclient_tcpip_init(FTClient* ft_client, const char* address, int port, char* error, size_t err_sz);
```

In this case, the file [ftclient-tcpip.c](https://github.com/andrenho/fortuna-terminal/blob/master/client-lib/ftclient-tcpip.c) needs to be included in the compilation, along with any libraries needed for TCP/IP (such as `-lw2_32` in Windows).

# Lua bindings

[Lua](https://www.lua.org/) bindings for the client library are available in the directory [client-lib/lua-bindings](https://github.com/andrenho/fortuna-terminal/tree/master/client-lib/lua-bindings).

The lua bindings already include PNG and TCP/IP support. They are also useful for generating pre-made text files that can be sent to the terminal.

Example usage:

```lua
local ftclient = require "ftclient"

local ft = ftclient.tcpip("localhost")
ft:print("Hello world!")
ft:mouse_enable(true)

while true do
    local e = ft:poll_event()
    if e then
        if e.type == 'keypress' then
            print(">> " .. e.key .. " <<")
        elseif e.type == 'mousepress' then
            print(e.button, e.pos_x, e.pos_y)
        end
    end
end
```