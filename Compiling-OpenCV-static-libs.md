For ease of install on the part of end users, SpotCheck links statically with OpenCV. OpenCV is not distributed as static libs, but can be compiled as a static library. First, download the OpenCV source code. Once you have done that, enter the source tree and:

```bash
cmake -DBUILD_SHARED_LIBS=OFF .
make -j8
```

Make sure that you remove whatever shared OpenCV libs you have on your system (e.g. brew remove opencv, etc.), and then:

```bash
# Note: `make install` is not easily reversible! If you want to reinstall the brew version of OpenCV with the  
# dylibs you have to go to /usr/local/lib/ and remove libopencv*.a, and you may have to use the force option
# in brew to properly symlink if you didn't delete absolutely everything created by make install.
make install
```