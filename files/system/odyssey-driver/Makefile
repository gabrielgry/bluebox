# SPDX-License-Identifier: GPL-2.0
# samsung-galaxybook (fork com suporte ao Odyssey Beast Mode)
#
# Compilar contra o kernel EM EXECUÇÃO (kernel-devel da mesma versão):
#   make KDIR=/usr/src/kernels/$(uname -r)
#
# O .ko tem o MESMO nome do módulo in-tree; instalado em
# /usr/lib/modules/$(uname -r)/extra/ ele tem precedência no modprobe.

obj-m += samsung-galaxybook.o

KDIR ?= /usr/src/kernels/$(shell uname -r)

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
