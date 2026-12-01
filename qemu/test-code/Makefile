# Custom vector ISA test programs.
#
# Inside the q-vela guest (Ubuntu 24.04 riscv64, GCC 13):
#     make
# Cross-compiling on the host (needs a RISC-V GCC 13 or later; GCC 12 and
# older do not accept vector registers in inline-asm clobber lists):
#     make CC=riscv64-unknown-linux-gnu-gcc
#
# gemmini_test_code/ is built separately (see the Gemmini README).

CC      ?= gcc
CFLAGS  ?= -O2
CFLAGS  += -march=rv64gcv
LDLIBS  += -lm

SRCS := $(wildcard test_*.c) vfrope_precision.c
BINS := $(SRCS:.c=)

.PHONY: all clean

all: $(BINS)

%: %.c
	$(CC) $(CFLAGS) -o $@ $< $(LDLIBS)

clean:
	rm -f $(BINS)
