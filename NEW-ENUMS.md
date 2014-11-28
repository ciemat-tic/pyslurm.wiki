```

ctypedef enum select_print_mode:
    SELECT_PRINT_HEAD
    SELECT_PRINT_DATA
    SELECT_PRINT_MIXED
    SELECT_PRINT_MIXED_SHORT
    SELECT_PRINT_BG_ID
    SELECT_PRINT_NODES
    SELECT_PRINT_CONNECTION
    SELECT_PRINT_ROTATE
    SELECT_PRINT_GEOMETRY
    SELECT_PRINT_START
    SELECT_PRINT_BLRTS_IMAGE
    SELECT_PRINT_LINUX_IMAGE
    SELECT_PRINT_MLOADER_IMAGE
    SELECT_PRINT_RAMDISK_IMAGE
    SELECT_PRINT_REBOOT
    SELECT_PRINT_RESV_ID
    SELECT_PRINT_START_LOC


ctypedef enum acct_gather_profile_info:
    ACCT_GATHER_PROFILE_DEFAULT
    ACCT_GATHER_PROFILE_DIR
    ACCT_GATHER_PROFILE_RUNNING


ctypedef enum jobacct_data_type:
    JOBACCT_DATA_ACT_CPUFREQ
    JOBACCT_DATA_CONSUMED_ENERGY
    JOBACCT_DATA_MAX_DISK_READ
    JOBACCT_DATA_MAX_DISK_READ_ID
    JOBACCT_DATA_MAX_DISK_WRITE
    JOBACCT_DATA_MAX_DISK_WRITE_ID
    JOBACCT_DATA_MAX_PAGES
    JOBACCT_DATA_MAX_PAGES_ID
    JOBACCT_DATA_MAX_RSS
    JOBACCT_DATA_MAX_RSS_ID
    JOBACCT_DATA_MAX_VSIZE
    JOBACCT_DATA_MAX_VSIZE_ID
    JOBACCT_DATA_MIN_CPU
    JOBACCT_DATA_MIN_CPU_ID
    JOBACCT_DATA_PIPE
    JOBACCT_DATA_RUSAGE
    JOBACCT_DATA_TOTAL
    JOBACCT_DATA_TOT_CPU
    JOBACCT_DATA_TOT_DISK_READ
    JOBACCT_DATA_TOT_DISK_WRITE
    JOBACCT_DATA_TOT_PAGES
    JOBACCT_DATA_TOT_RSS
    JOBACCT_DATA_TOT_VSIZE


ctypedef enum ctx_keys:
    SLURM_STEP_CTX_CRED
    SLURM_STEP_CTX_HOST
    SLURM_STEP_CTX_JOBID
    SLURM_STEP_CTX_NUM_HOSTS
    SLURM_STEP_CTX_RESP
    SLURM_STEP_CTX_STEPID
    SLURM_STEP_CTX_SWITCH_JOB
    SLURM_STEP_CTX_TASKS
    SLURM_STEP_CTX_TID
    SLURM_STEP_CTX_USER_MANAGED_SOCKETS


ctypedef  launch_tasks_response_msg:
    uint32_t return_code
    char    *node_name
    uint32_t srun_node_id
    uint32_t count_of_pids
    uint32_t *local_pids
    uint32_t *task_ids
ctypedef launch_tasks_response_msg  launch_tasks_response_msg_t


ctypedef  task_ext_msg:
    uint32_t num_tasks
    uint32_t *task_id_list
    uint32_t return_code
    uint32_t job_id
    uint32_t step_id
ctypedef task_ext_msg  task_exit_msg_t

ctypedef  srun_ping_msg:
    uint32_t job_id
    uint32_t step_id
ctypedef srun_ping_msg  srun_ping_msg_t


ctypedef  srun_job_complete_msg:
    uint32_t job_id
    uint32_t step_id
ctypedef srun_job_complete_msg  srun_job_complete_msg_t

ctypedef  srun_timeout_msg:
    uint32_t job_id
    uint32_t step_id
    time_t   timeout
ctypedef srun_timeout_msg  srun_timeout_msg_t


ctypedef  srun_user_msg:
    uint32_t job_id
    char *msg
ctypedef srun_user_msg  srun_user_msg_t


ctypedef  srun_node_fail_msg:
    uint32_t job_id
    char *nodelist
    uint32_t step_id
ctypedef srun_node_fail_msg  srun_node_fail_msg_t


ctypedef  srun_step_missing_msg:
    uint32_t job_id
    char *nodelist
    uint32_t step_id
ctypedef srun_step_missing_msg  srun_step_missing_msg_t


ctypedef  submit_response_msg:
    uint32_t job_id
    uint32_t step_id
    uint32_t error_code
ctypedef submit_response_msg  submit_response_msg_t


ctypedef  job_sbcast_cred_msg:
    uint32_t      job_id
    slurm_addr_t  *node_addr
    uint32_t      node_cnt
    char         *node_list
    sbcast_cred_t *sbcast_cred
ctypedef job_sbcast_cred_msg  job_sbcast_cred_msg_t


ctypedef  slurm_license_info:
    char *name
    uint32_t total
    uint32_t in_use
    uint32_t available
    uint8_t remote
ctypedef slurm_license_info  slurm_license_info_t


ctypedef  license_info_msg:
    time_t last_update
    uint32_t num_lic
    slurm_license_info_t *lic_array
ctypedef license_info_msg  license_info_msg_t


ctypedef  slurm_step_ctx_params_t:
    uint16_t ckpt_interval
    uint32_t cpu_count
    uint32_t cpu_freq
    uint16_t exclusive
    char *features
    uint16_t immediate
    uint32_t job_id
    uint32_t pn_min_memory
    char *ckpt_dir
    char *gres
    char *name
    char *network
    uint32_t profile
    uint8_t no_kill
    uint32_t min_nodes
    uint32_t max_nodes
    char *node_list
    bool overcommit
    uint16_t plane_size
    uint16_t relative
    uint16_t resv_port_cnt
    uint32_t task_count
    uint16_t task_dist
    uint32_t time_limit
    uid_t uid
    uint16_t verbose_level


ctypedef  slurm_step_launch_params_t:
    char *alias_list
    uint32_t argc
    char **argv
    uint32_t envc
    char **env
    char *cwd
    bool user_managed_io
    uint32_t msg_timeout
    bool buffered_stdio
    bool labelio
    char *remote_output_filename
    char *remote_error_filename
    char *remote_input_filename
    slurm_step_io_fds_t local_fds
    uint32_t gid
    bool multi_prog
    uint32_t slurmd_debug
    bool parallel_debug
    uint32_t profile
    char *task_prolog
    char *task_epilog
    uint16_t cpu_bind_type
    char *cpu_bind
    uint32_t cpu_freq
    uint16_t mem_bind_type
    char *mem_bind
    uint16_t max_sockets
    uint16_t max_cores
    uint16_t max_threads
    uint16_t cpus_per_task
    uint16_t task_dist
    char *partition
    bool preserve_env
    char *mpi_plugin_name
    uint8_t open_mode
    char *acctg_freq
    bool pty
    char *ckpt_dir
    char *restart_dir
    char **spank_job_env
    uint32_t spank_job_env_size


ctypedef  slurm_step_launch_callbacks_t:
    void (*step_complete)(srun_job_complete_msg_t *)
    void (*step_signal)(int)
    void (*step_timeout)(srun_timeout_msg_t *)
    void (*task_start)(launch_tasks_response_msg_t *)
    void (*task_finish)(task_exit_msg_t *)

ctypedef  slurm_allocation_callbacks_t:
    void (*ping)(srun_ping_msg_t *)
    void (*job_complete)(srun_job_complete_msg_t *)
    void (*timeout)(srun_timeout_msg_t *)
    void (*user_msg)(srun_user_msg_t *)
    void (*node_fail)(srun_node_fail_msg_t *)
    void (*job_suspend)(suspend_msg_t *)



ctypedef  slurm_trigger_callbacks_t:
    void (*acct_full)()
    void (*dbd_fail)()
    void (*dbd_resumed)()
    void (*db_fail)()
    void (*db_resumed)()


```

I DONT KNOW HOW TO THIS

```
ypedef struct slurm_step_io_fds {
    struct {
        int fd;
        uint32_t taskid;
        uint32_t nodeid;
    } in, out, err;
} slurm_step_io_fds_t;

```