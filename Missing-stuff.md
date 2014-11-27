These are some personal notes of the ongoing process of me earning some new stuff, so do not take it seriously


As far as I know, this is not implemented

(present in slurm.pdx, not in pyslurm.pyx
```
	#
	# JobSteps
	#

	cdef extern int slurm_get_job_steps (time_t, uint32_t, uint32_t, job_step_info_response_msg_t **, uint16_t)
	cdef extern void slurm_free_job_step_info_response_msg (job_step_info_response_msg_t *)
	cdef extern slurm_step_layout_t *slurm_job_step_layout_get (uint32_t, uint32_t)
	cdef extern void slurm_job_step_layout_free (slurm_step_layout *)
	cdef extern int slurm_job_step_stat (uint32_t, uint32_t, char *, job_step_stat_response_msg_t **)
	cdef extern int slurm_job_step_get_pids (uint32_t, uint32_t, char *, job_step_pids_response_msg_t **)
	cdef extern void slurm_job_step_pids_free (job_step_pids_t *)
	cdef extern void slurm_job_step_pids_response_msg_free (void *)
	cdef extern void slurm_job_step_stat_free (job_step_stat_t *)
	cdef extern void slurm_job_step_stat_response_msg_free (void *)
	cdef extern int slurm_update_step (step_update_request_msg_t * step_msg)
```


###Weird stuff

Renaming on pyslurm.pyx . This is done by creating a function with a different name to call slurm.pdx, which contains original C name
- slurm_job_cpus_allocated_on_node to __cpus_allocated_on_node
- slurm_job_cpus_allocated_on_node_id to  __cpus_allocated_on_node_id
- slurm_free_job_info_msg to __free()

Object-oriented stuff
- JObs, nodes, partitions and probably something else are objects now. 
- they all have methods with the same name. That explains the __free() renaming, for example.
- I am not sure it is tested (specially regarding memory leaks) so check it carefully

Not defined constants on slurm.pdx . Added now by me. 
- enum: SLURM_VERSION_NUMBER

Constants with hard-typed value:
- enum: SYSTEM_DIMENSIONS = 4
- enum: HIGHEST_DIMENSIONS = 5


Different value returned
- cpdef list slurm_load_slurmd_status():   this one returns an integer on slurm.h . Also inside the code it seems to return a dictionary, so I have changed declaration (this is the original one)

Different everything
- slurm_load_jobs (slurm.h) is apparently implemented as __load . Also, they expect to return two values (tupla or something) but it just returns an error ID (both the original one and the new implementation)


Not working
- 	a = pyslurm.slurm_load_slurmd_status() of slurm_node_xml.py does not seem to be working. Maybe my fault, check it 

- class NODE seems to crash. Proff if on slurm_xml.py  

Trigger clear: 
- This is a wrapper over slurm_clear_trigger. For some reason it does not work like strigger function. It is oversimplified. I think it should be after 
```
		if ID:
			trigger_clear.res_type = TRIGGER_RES_TYPE_JOB  #1
```

#### Known problems

slurm_node_xml.py does not work because of 
```
python2.6: error: slurm_pid2jobid: Connection refused
```
and this seems to be due to some RPC stuff. Learn what it is and solve it. 


slurm_xml.py  
- disabled some step stuff. It is all commented, 
- Crashes!


Test topology