###NOT DEFINED
```c
typedef struct slurm_job_credential slurm_cred_t;
typedef struct allocation_msg_thread allocation_msg_thread_t;
typedef struct sbcast_cred sbcast_cred_t;		/* opaque data type */

/*****************************************************************************\
 *	DEFINITIONS FOR INPUT VALUES
\*****************************************************************************/

(not sure if this is neccesary)

#define MAX_TASKS_PER_NODE 128   <--- this one is not defined (with an enum or whatever) but is employed on 	ctypedef struct slurm_ctl_conf:

#define SLURM_BATCH_SCRIPT (0xfffffffe)
#define SLURM_ID_HASH_NUM 10000000000

#define SLURM_ID_HASH(_jobid, _stepid) \
	(uint64_t)((uint64_t)_stepid * SLURM_ID_HASH_NUM + _jobid)
#define SLURM_ID_HASH_JOB_ID(hash_id) (uint32_t)(hash_id % SLURM_ID_HASH_NUM)
#define SLURM_ID_HASH_STEP_ID(hash_id) (uint32_t)(hash_id / SLURM_ID_HASH_NUM)

---

#define	JOB_STATE_BASE	0x00ff	/* Used for job_states above */
#define	JOB_STATE_FLAGS	0xff00	/* Used for state flags below */
#define	JOB_COMPLETING	0x8000	/* Waiting for epilog completion */
#define	JOB_CONFIGURING	0x4000	/* Allocated nodes booting */
#define	JOB_RESIZING	0x2000	/* Size of job about to change, flag set
				 * before calling accounting functions
				 * immediately before job changes size */
#define JOB_SPECIAL_EXIT 0x1000 /* Requeue an exit job in hold */
#define JOB_REQUEUE_HOLD 0x0800 /* Requeue any job in hold */
#define JOB_REQUEUE      0x0400 /* Requeue job in completing state */

#define READY_JOB_FATAL	   -2	/* fatal error */
#define READY_JOB_ERROR    -1	/* ordinary error */
#define READY_NODE_STATE 0x01	/* node is ready */
#define READY_JOB_STATE  0x02	/* job is ready to execute */

#define MAIL_JOB_BEGIN    0x0001	/* notify when job begins */
#define MAIL_JOB_END      0x0002	/* notify when job ends */
#define MAIL_JOB_FAIL     0x0004	/* notify if job fails */
#define MAIL_JOB_REQUEUE  0x0008	/* notify if job requeued */

#define NICE_OFFSET 10000	/* offset for job's nice value */





```

#### UPDATE (API CHANGES OR WHATEVER)
```
	cdef enum job_states:added 
JOB_BOOT_FAIL

	cdef enum job_state_reason: added
		WAIT_BLOCK_MAX_ERR
		WAIT_BLOCK_D_ACTION
		WAIT_CLEANING
		WAIT_PROLOG
		WAIT_QOS
		WAIT_ACCOUNT



	cdef enum select_jobdata_type:
		SELECT_JOBDATA_CLEANING
		SELECT_JOBDATA_NETWORK
```

####DEFINED WITH A DIFFERENT NAME

