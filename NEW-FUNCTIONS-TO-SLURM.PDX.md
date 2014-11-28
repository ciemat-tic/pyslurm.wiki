```
/*****************************************************************************\
*  RESOURCE ALLOCATION FUNCTIONS
\*****************************************************************************/

cdef extern void slurm_init_job_desc_msg  (  job_desc_msg_t*)
cdef extern int slurm_allocate_resources ( )
cdef extern resource_allocation_response_msg_t*  slurm_allocate_resources_blocking ( )
cdef extern void slurm_free_resource_allocation_response_msg ( )
cdef extern void slurm_free_job_alloc_info_response_msg ( )
cdef extern int slurm_allocation_lookup ( )
cdef extern int slurm_allocation_lookup_lite ( )
cdef extern char* slurm_read_hostfile  (  char* int)
cdef extern allocation_msg_thread_t* slurm_allocation_msg_thr_create ( )
cdef extern void slurm_allocation_msg_thr_destroy ( )
cdef extern int slurm_submit_batch_job ( )
cdef extern void slurm_free_submit_response_response_msg ( )
cdef extern int slurm_job_will_run  (  job_desc_msg_t*)
cdef extern int slurm_sbcast_lookup  (  uint32_t job_sbcast_cred_msg_t**)
cdef extern void slurm_free_sbcast_cred_msg  (  job_sbcast_cred_msg_t*)


def extern int slurm_load_licenses  (  time_t license_info_msg_t** uint16_t)
cdef extern void slurm_free_license_info_msg  (  license_info_msg_t*)

/*****************************************************************************\
*  SLURM TASK SPAWNING FUNCTIONS
\*****************************************************************************/
cdef extern void slurm_step_ctx__t_init  (  slurm_step_ctx__t*)
cdef extern slurm_step_ctx_t* slurm_step_ctx_create ( )
cdef extern slurm_step_ctx_t*  slurm_step_ctx_create_timeout ( )
cdef extern slurm_step_ctx_t*  slurm_step_ctx_create_no_alloc ( )
cdef extern int slurm_step_ctx_get  (slurm_step_ctx_t* ctx, int ctx_key, ...)
cdef extern int slurm_jobinfo_ctx_get  (  switch_jobinfo_t* int void*)
cdef extern int slurm_step_ctx_daemon_per_node_hack ( )
cdef extern int slurm_step_ctx_destroy  (  slurm_step_ctx_t*)
cdef extern void slurm_step_launch__t_init  (  slurm_step_launch__t*)
cdef extern int slurm_step_launch ( )
cdef extern int slurm_step_launch_add ( )
cdef extern int slurm_step_launch_wait_start  (  slurm_step_ctx_t*)
cdef extern void slurm_step_launch_wait_finish  (  slurm_step_ctx_t*)
cdef extern void slurm_step_launch_abort  (  slurm_step_ctx_t*)
cdef extern void slurm_step_launch_fwd_signal  (  slurm_step_ctx_t* int)
cdef extern void slurm_step_launch_fwd_wake  (  slurm_step_ctx_t*)
cdef extern int slurm_mpi_plugin_init  (  char*)


/*****************************************************************************\
*  SLURM CONTROL CONFIGURATION READ/PRINT/UPDATE FUNCTIONS
\*****************************************************************************/
cdef extern void slurm_init_update_step_msg ( )

/*****************************************************************************\
*  SLURM JOB CONTROL CONFIGURATION READ/PRINT/UPDATE FUNCTIONS
\*****************************************************************************/
cdef extern void slurm_get_job_stderr(  char* int job_info_t*)
cdef extern void slurm_get_job_stdin(  char* int job_info_t*)
cdef extern void slurm_get_job_stdout(  char* int job_info_t*)
cdef extern int slurm_load_job_user  (  job_info_msg_t** uint32_t uint16_t)
cdef extern uint32_t slurm_xlate_job_id  (  char*)


/*****************************************************************************\
*  SLURM JOB STEP CONFIGURATION READ/PRINT/UPDATE FUNCTIONS
\*****************************************************************************/

cdef extern void slurm_print_job_step_info_msg ( )
cdef extern void slurm_print_job_step_info ( )
cdef extern char* slurm_sprint_job_step_info  (  job_step_info_t* int)

/*****************************************************************************\
*  SLURM NODE CONFIGURATION READ/PRINT/UPDATE FUNCTIONS
\*****************************************************************************/

cdef  extern int slurm_load_node_single  (  node_info_msg_t** char* uint16_t)
cdef  extern int slurm_get_node_energy ( )

---

cdef  extern int slurm_checkpoint_requeue  (  uint32_t uint16_t char*)

---

cdef extern void slurm_init_trigger_msg  (  trigger_info_t*)

```