###  Compiling the code
_make -f Makefile.ch4_
### Running the code
To launch the code on two processes type
_mpirun_ _-np_ _2_  _./ch4_

### Needed libraries 
1. Compile **GCC** 

2. Parallel computing library **OPEN-MPI** 

   Download the latest source code from _https://www-lb.open-mpi.org/software/ompi/v4.0/_

   unzip the file, then from inside the unzipped folder do the following

   type "./configure --prefix=/Users/enrico/software/openmpi"

   type "make" 

   type "make install"

3. Data handling library **HDF5**
   Download the latest source code from _https://www.hdfgroup.org/downloads/hdf5/source-code/_
   unzip the file, then from inside the unzipped folder do the following
   type "./configure --enable-parallel --prefix=/Users/enrico/software/hdf5"
   type "make" 
   type "make install"


