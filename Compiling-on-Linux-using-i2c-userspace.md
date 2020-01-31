[CryptoAuthLib](https://github.com/MicrochipTech/cryptoauthlib) is a portable C library meant to be used in a wide variety of devices (mainly microcontrollers). The hardware abstraction layer (HAL) enables a common interface which does not depend on the underlying hardware. For exmample, this library can be used from Linux using i2c or even [using a USB interface](https://www.microchip.com/DevelopmentTools/ProductDetails.aspx?PartNO=AT88CK590) on a PC.

CryptoAuthLib provides [several HALs](https://github.com/MicrochipTech/cryptoauthlib/tree/master/lib/hal), including [Linux i2c userspace](https://github.com/MicrochipTech/cryptoauthlib/blob/master/lib/hal/hal_linux_i2c_userspace.c). ~Unfortunately, MicroChip does not provide a makefile for this platform. We can make our own or hack the one from [cryptoauth-openssl-engine](https://github.com/MicrochipTech/cryptoauth-openssl-engine)—an OpenSSL Engine implementation using ATECC508. The modified Makefile is available as a [gist](https://gist.github.com/DurandA/431f68ea3b10672938742fda133f0432). To use it, copy the makefile on the root of the CryptoAuthLib folder and `make libcryptoauth`. It will create a static library *libcryptoauth.a* in the *.build* folder.~ Build CryptoAuthLib with CMake:
```sh
$ export CFLAGS="-DATCA_NO_POLL=1"
$ cmake . -DATCA_BUILD_SHARED_LIBS=OFF -DATCA_HAL_I2C=ON
$ make
```

Once compiled, the library can be used on any Linux machine with i2c headers (e.g. Raspberry Pi or C.H.I.P.) or using a using a USB->i2c adapter (e.g. [CP2112](https://www.aliexpress.com/wholesale?SearchText=CP2112) which is supported on Kernel >= 3.15).

The example can be compiled using `gcc -Wall -std=c99 -I/home/pi/cryptoauthlib/lib crypto.c /home/pi/cryptoauthlib/lib/libcryptoauth.a -o crypto`.