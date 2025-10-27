# Treat hello.c as a module and produce hello.ko
obj-m += hello.o  # hello.o is the target

# Enable BTF generation
KBUILD_CFLAGS += -g -O2

all:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules

clean:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean



# hello.c
#    │
#    ▼
# compile using Makefile
#    │
#    ▼
# hello.ko (kernel object)
#    │
#    ▼
# sudo insmod hello.ko
#    │
#    ▼
# Kernel Module Loader
#    │   └─ allocate memory
#    │   └─ link kernel symbols (printk, BPF APIs)
#    │   └─ load BTF info for kFuncs
#    │
#    ▼
# Call hello_init()
#    │   └─ printk logs "Hello, world!"
#    │   └─ register kFunc (bpf_strstr) with BPF
#    ▼
# Module is live in kernel
#    │
#    └─ Can now be used by kernel or BPF programs

# Domain	Why kfuncs fit perfectly	Why helpers fail
# Networking	Deep typed access to stack internals	Helpers too generic
# Memory management	Dynamic allocation / lifetime tracking	No dynamic memory support
# Security (LSM)	Access to credentials, inodes	Helpers can’t expose kernel structs
# Tracing & observability	Subsystem-specific insights	Helpers global & limited
# Drivers / Vendors	Custom per-device APIs	Helpers global only
# Scheduler	Inspect kernel structures safely	Helpers too static
# Filesystem	Typed access to inodes/files	Unsafe in helpers
# Testing / R&D	Quick dynamic APIs	Helpers require kernel patching