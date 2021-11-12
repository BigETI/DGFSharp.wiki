DGF strings essentially start with character count (1 byte) and preceds with the string contents as an ANSI string.
However if the size is `0xFF`, then the next two bytes contain the actual length of the string, then preceds with the string contents as an ANSI string.

Example:

```
Hello world!
```

```
[ 0x0C, 0x48, 0x65, 0x6C, 0x6C, 0x6F, 0x20, 0x77, 0x6F, 0x72, 0x6C, 0x64, 0x21 ]
```

---

```
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
```

```
[ 0xFF, 0xBD, 0x01, 0x4C, 0x6F, 0x72, 0x65, 0x6D, ... ]
```