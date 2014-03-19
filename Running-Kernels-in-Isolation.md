As well as providing an interface via the OpenCL 1.2 runtime API, Oclgrind also has a lightweight method of running a single kernel in isolation from any OpenCL host code. This interface is provided via the `oclgrind-kernel` command, which takes as input a simulator file describing how to run the kernel. Most of the flags that are accepted by `oclgrind` are also accepted by `oclgrind-kernel` (use `--help` to see a full list of available options). By default, `oclgrind-kernel` will not output anything, other than any errors it encounters when running the kernel. To dump the contents of global memory after the kernel has finished, use the `-g` flag.

The format of the simulator file should follow this structure:

    kernel_file
    kernel_name
    global size
    local size

    argument 0 descriptor

    argument 1 descriptor

    ...

    argument N descriptor

* **kernel_file**: This is the filename containing the kernel you wish to run in either OpenCL C (.cl) or SPIR (.bc) form.
* **kernel_name**: This is the name of the kernel you wish to run.
* **global size**: This is a tuple specifying the global size (NDRange) you wish to run.
* **local size**: This is a tuple specifying the local size (work-group size) you wish to use.

### Argument Descriptors 

**WARNING: The format of these argument descriptors is likely to change when this is reworked to become much easier to use.**

Arguments are defined with a tag to indicate whether they are scalar values (`s`), buffers (`b`) or local memory (`l`). The tag is followed by a decimal integer specifying the size of the argument and then hex values specifying the value that each byte of the argument should take (little-endian). For example:

A scalar `int` argument with the value 42 would be defined like this:

    s 4
    2A 00 00 00

A `global int *` buffer with 4 elements with values from 256-259 would be defined like this:

    b 16
    00 01 00 00
    01 01 00 00
    02 01 00 00
    03 01 00 00

A 1KB local memory buffer would be defined like this (do not specify the contents of local memory arguments):

    l 1024

There is currently no way to define an image argument. This method of specifying kernel arguments is not ideal, since it is difficult to define large buffers or work-with floating point data types. This will be reworked at some point to make it much easier to use.

### Vector Addition Example

Given the following integer vector addition kernel:

    kernel void vecadd(global int *a, global int *b, global int *c, int size)
    {
      int i = get_global_id(0);
      if (i < size)
      {
        c[i] = a[i] + b[i];
      }
    }

We can write a simulator file with the following contents:

    vecadd.cl
    vecadd
    8 1 1
    4 1 1

    b 32
    00 00 00 00
    01 00 00 00
    02 00 00 00
    03 00 00 00
    04 00 00 00
    05 00 00 00
    06 00 00 00
    07 00 00 00

    b 32
    08 00 00 00
    09 00 00 00
    0A 00 00 00
    0B 00 00 00
    0C 00 00 00
    0D 00 00 00
    0E 00 00 00
    0F 00 00 00

    b 32
    00 00 00 00
    00 00 00 00
    00 00 00 00
    00 00 00 00
    00 00 00 00
    00 00 00 00
    00 00 00 00
    00 00 00 00

    s 4
    10 00 00 00
Here we've initialised the first buffer (`a`) to contain the values 0-7, the second buffer (`b`) to contain the values 8-15, and the output buffer (`c`) to all zeros. The scalar `size` argument is set to 16.

When we run this with `oclgrind-kernel`, we get the following output:

    $ oclgrind-kernel -g vecadd.sim
    Global Memory:
    
       1000000000000: 00 00 00 00
       1000000000004: 01 00 00 00
       1000000000008: 02 00 00 00
       100000000000C: 03 00 00 00
       1000000000010: 04 00 00 00
       1000000000014: 05 00 00 00
       1000000000018: 06 00 00 00
       100000000001C: 07 00 00 00
       2000000000000: 08 00 00 00
       2000000000004: 09 00 00 00
       2000000000008: 0A 00 00 00
       200000000000C: 0B 00 00 00
       2000000000010: 0C 00 00 00
       2000000000014: 0D 00 00 00
       2000000000018: 0E 00 00 00
       200000000001C: 0F 00 00 00
       3000000000000: 08 00 00 00
       3000000000004: 0A 00 00 00
       3000000000008: 0C 00 00 00
       300000000000C: 0E 00 00 00
       3000000000010: 10 00 00 00
       3000000000014: 12 00 00 00
       3000000000018: 14 00 00 00
       300000000001C: 16 00 00 00
Here we can see each of the three buffers (notice that different buffers can be identified by the most significant byte of the address), and can verify that the output buffer contains the correct result.