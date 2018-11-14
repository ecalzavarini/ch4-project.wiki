The **_param.in_**  file contains all the input parameters the code needs to be used.
Here below an attempt of explaining the meaning of each one of them and the values they can take (denoted {val}).

***
Parameter for resuming the final state of a previous simulation

* **resume {val}**, resume the simulation from previous output files, attempts to read _pop.h5_ for eulerian data and _part.h5_ for lagrangain data. Takes values {1} for yes and {0} for no.
* **resume_u {val}**, resume the populations needed for the velocity (u) and density fields. Takes values {1} for yes and <0> for no. 
* **resume_t {val}**, resume the populations needed for the temperature field (t). Takes values {1} for yes and {0} for no. 
* **resume_s {val}**, resume the populations needed for the scalar field (s). Takes values {1} for yes and {0} for no. 

***
Parameters for setting the spatial resolution

* **NX {val}**, number of grid points along the X direction, {val} must be an integer number
* **NY {val}**, number of grid points along the Y direction, {val} must be an integer number
* **NZ {val}**, number of grid points along the Z direction, {val} must be an integer number

* **SX {val}**, domain size along the X direction, {val} can be a floating point number
* **SY {val}**, domain size along the X direction, {val} can be a floating point number
* **SZ {val}**, domain size along the X direction, {val} can be a floating point number

**NOTE:** when the code is used in the _streaming mode_, one should set SX=NX, SY=NY, SZ=NZ. If the code is used in _finite volume mode_ they can instead be different.


***
Time stepping parameters and output periodicity 

* **time_dt {val}**, time step size, {1.0} in streaming mode, can be different in finite-volume mode
* **time_start {val}**, set the initial counter time
* **time_end {val}**, set the final time of the simulation
* **time_dump_field {val}** define the time interval for writing the eulerian fields during runtime. Eulerian fields are written in binary _HDF5_ data format together with a companion *xdmf* file into the directory _RUN_.
* **time_dump_diagn {val}** define the time interval for writing the diagnostic measurements, which are written into several ASCII files with the extension _.dat_

***
Parameters for the dynamics of the velocity field 

* **tau_u {val}** the relaxation time for the BGK equation for dynamics of the velocity and density fields. It is related to the cinematic viscosity _nu_ as _nu_ = (tau_u - 0.5)/3 therefore {val}>0.5 the suggested upper bound is {val}<2
* **nu_add {val}** additional extra viscosity added to the system as an extra force. NOTE: for the moment it works only if the system is fully periodic.

* **ym_wall_velocity_x 0.1** 
* **ym_wall_velocity_z 0**
* **yp_wall_velocity_x -0.01**
* **yp_wall_velocity_z 0**

* **Amp_x 0.000**
* **Amp_y 0.000**
* **Amp_z 0.000**

* **noise_u 1.e-6**

***
Parameters for setting the dynamics of the temperature field

* **tau_t 0.55** the relaxation time for the BGK equation for dynamics of the temperature. It is related to the thermal diffusivity kappa as kappa = (tau_t - 0.5)/3 therefore {val}>0.5 the suggested upper bound is {val}<2

* **T_bot  0.5**
* **T_top -0.5**
* **T_ref  0.0**
* **T_ref2 0.0**
* **grad_T_bot 0.0   -0.0078125**
* **grad_T_top 0.0   -0.0078125**

* **beta_t  0.0001  0.00006944444444444**
* **beta2_t 0.0**

* **noise_t 0.0 3.e-17**

* **gravity_x 0.0**  
* **gravity_y 1.0 ** 
* **gravity_z 0.0**

* **Amp_t** 0.0  0.0016  3.91971e-05   0.00005  0.00130208333333333 
* **attenuation** 0.0390625  

***
Parameters related to melting functionalities 

* **T_solid -0.5**
* **latent_heat 1**
* **specific_heat 1**
* **tau_solid 1.1**
* **layer_height 20**
* **cavity_radius 40**
* **cavity_SX 50**
* **cavity_SY 25**
* **cavity_SZ 50**

***
Parameters for the scalar field

* **tau_s 0.8**
* **S_bot 1.**
* **S_top 0.**
* **S_ref 0.0**

* **beta_s 0.001897778**

* **Amp_s 0.01**

***
Paramters for the lagrangian particle tracking

* **time_dump_lagr <val>**, define the time interval for writing the full particle informations during runtime. Particles  are written in binary _HDF5_ data format together with a companion *xdmf* file into the directory _RUN_. Shall be an integer number
* **particle_number <val>**, Total (global) number of particles in the simulation

* **particle_radius_types <val>**, number of radius classes (or types) in the simulation
* **particle_radius_min <val>**, minimum particle radius
* **particle_radius_max <val>**, maximal particle radius

* **particle_density_types <val>**
* **particle_density_min <val>**
* **particle_density_max <val>**

* **tau_drag_types <val>**
* **tau_drag_min <val>**
* **tau_drag_max <val>**

* **beta_coeff_types <val>**
* **beta_coeff_min <val>**
* **beta_coeff_max <val>**

* **gravity_coeff_types 10**
* **gravity_coeff_min 0.1**
* **gravity_coeff_max 10**

* **aspect_ratio_types 10**
* **aspect_ratio_min 1.**
* **aspect_ratio_max 10.**

* **gyrotaxis_velocity_types 1**
* **gyrotaxis_velocity_min 0.001**
* **gyrotaxis_velocity_max 0.002**

* **rotational_diffusion_types 1**
* **rotational_diffusion_min 0.001**
* **rotational_diffusion_max 0.001**

* **swim_velocity_types 1**
* **swim_velocity_min 1.0**
* **swim_velocity_max 1.0**

* **jump_time_types 1**
* **jump_time_min 10.0**
* **jump_time_max 10.0**

* **critical_shear_rate_types 1**
* **critical_shear_rate_min 0.0**
* **critical_shear_rate_max 100.**

* **tau_polymer 50000**
* **nu_polymer  0.14**