For ease of install on the part of end users, SpotCheck links statically with OpenCV. OpenCV is not distributed as static libs, but can be compiled as a static library. First, download the OpenCV source code. Once you have done that, enter the source tree and:

```bash
cmake -DBUILD_SHARED_LIBS=OFF .
make -j8
```

Make sure that you remove whatever shared OpenCV libs you have on your system (e.g. brew remove opencv, etc.), and then:
```bash
make install
```