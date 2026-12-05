# Top-level Makefile for modern1
# Builds the Fortran project using gfortran

.PHONY: all clean

all:
	$(MAKE) -C src

clean:
	$(MAKE) -C src clean

run: all
	cd src && ./test_program
