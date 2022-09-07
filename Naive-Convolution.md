The naive runner implements a naive convolution for accuracy validation.

In order to validate the accuracy of the naive runner, do
```
./build/tools/verify_conv && python python/verify.py
```
This should print out (for the first conv of Resnet50)
```
Success!
```