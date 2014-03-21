### Basic Usage
The simplest way of using Oclgrind is via the ```oclgrind``` command. This command will run an application and make Oclgrind the only available OpenCL platform and device visible to that application. To use it, simply prefix the command you would use with ```oclgrind```:

    oclgrind ./application arg1 arg2 ... argN

If an OpenCL kernel performs an invalid memory access when running with Oclgrind, the details of the error will be printed to ```stderr```. For example, a kernel that reads past the end of a buffer may produce this error message:
```
Invalid read of size 4 at global memory address 1000000000040
        Work-item:  Global(16,0,0) Local(0,0,0)
        Work-group: (16,0,0)
        Kernel:     vecadd
        %tmp8 = load float addrspace(1)* %tmp7, align 4, !dbg !47
        At line 16 of input.cl
```

### Using Oclgrind via the OpenCL ICD
Oclgrind can also be used via the OpenCL ICD, as long as an ICD loading point has been created (see [here](https://github.com/jrprice/Oclgrind/wiki/Building-and-Installing)). If installed correctly, Oclgrind will appear as a platform when an application calls ```clGetPlatformIDs()```, alongside any other OpenCL platforms installed on your system. To enable interactive debugging when using the ICD, export the environment variable ```OCLGRIND_INTERACTIVE=1```.

### Additional Notes
To view the SPIR that is generated for an application, pass the ```--dump-spir``` flag to ```oclgrind``` or export the environment variable ```OCLGRIND_DUMP_SPIR=1```. This will cause the compiler to save the OpenCL and SPIR kernels to ```/tmp/oclgrind_HEXSTRING.{cl,bc,s}```.

Since it is interpreting an abstract intermediate representation and bounds-checking each memory access, Oclgrind will run very slowly (typically a few orders of magnitude slower than a regular CPU implementation). Therefore, it is recommended to run your application with a small problem if possible. Oclgrind also has a 'quick-mode' which can be enabled by passing it the `-q` flag (or setting `OCLGRIND_QUICK=1`). When using quick-mode, Oclgrind will only run the first and last work-group for each kernel.