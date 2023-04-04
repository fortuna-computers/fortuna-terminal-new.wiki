# Client library

Instead of sending bytes to the terminal, a client library can be used to automate this process. The library is available in the directory `client-lib`.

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
}
```

This list with all library functions can be found in the header file: [ftclient.h](https://github.com/andrenho/fortuna-terminal/blob/master/client-lib/ftclient.h).

To compile the example above, just compile the file along with [ftclient.c](https://github.com/andrenho/fortuna-terminal/blob/master/client-lib/ftclient.c).