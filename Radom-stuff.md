Bool was crashing, so I have replaced them with uint32_t . We'll see



```

cdef extern int slurm_allocate_resources (job_desc_msg_t * job_description):
	u""" Allocate resources for a job request.  If the requested resources are not immediately available, the slurmctld will send the job_alloc_resp_msg to the sepecified node and port.
	:param job_desc_msg  msg- description of resource allocation requestE

	
	:returns: esponse to request.  This only represents a job allocation if resources are immediately.  Otherwise it just contains the job id of the enqueued job request.
	:rtype: job_alloc_resp_msg

	:returns:  0 on success, otherwise return -1 and set errno to indicate the error
	:rtype: int
	"""

	slurm.resource_allocation_response_msg_t **response_msg = NULL
	out = slurm.slurm_allocate_resources(job_description, response_msg)
	return response_msg, out
	




cdef extern resource_allocation_response_msg_t* slurm_allocate_resources_blocking (const job_desc_msg_t *, time_t,void (*pending_callback)(uint32_t))
	u""" 
	:param TYPE NAME: USE

	:returns: user defined job descriptor
	:rtype: job_desc_msg
	"""

cdef extern void slurm_free_resource_allocation_response_msg (resource_allocation_response_msg_t *)
	u""" initialize job descriptor with default values
	:param TYPE NAME: USE

	:returns: user defined job descriptor
	:rtype: job_desc_msg
	"""

cdef extern void slurm_free_job_alloc_info_response_msg (job_alloc_info_response_msg_t *)
	u""" initialize job descriptor with default values
	:param TYPE NAME: USE

	:returns: user defined job descriptor
	:rtype: job_desc_msg
	"""


cdef extern int slurm_allocation_lookup (uint32_t job_id, job_alloc_info_response_msg_t **)
	u""" initialize job descriptor with default values
	:param TYPE NAME: USE

	:returns: user defined job descriptor
	:rtype: job_desc_msg
	"""


cdef extern int slurm_allocation_lookup_lite (uint32_, resource_allocation_response_msg_t **)
	u""" initialize job descriptor with default values
	:param TYPE NAME: USE

	:returns: user defined job descriptor
	:rtype: job_desc_msg
	"""


cdef extern char* slurm_read_hostfile (char*, int)
	u""" initialize job descriptor with default values
	:param TYPE NAME: USE

	:returns: user defined job descriptor
	:rtype: job_desc_msg
	"""


cdef extern allocation_msg_thread_t* slurm_allocation_msg_thr_create (uint16_t *, const slurm_allocation_callbacks_t *)
	u""" initialize job descriptor with default values
	:param TYPE NAME: USE

	:returns: user defined job descriptor
	:rtype: job_desc_msg
	"""


cdef extern void slurm_allocation_msg_thr_destroy (allocation_msg_thread_t *)
	u""" initialize job descriptor with default values
	:param TYPE NAME: USE

	:returns: user defined job descriptor
	:rtype: job_desc_msg
	"""


cdef extern int slurm_submit_batch_job (job_desc_msg_t *, submit_response_msg_t **)
	u""" initialize job descriptor with default values
	:param TYPE NAME: USE

	:returns: user defined job descriptor
	:rtype: job_desc_msg
	"""


cdef extern void slurm_free_submit_response_response_msg (submit_response_msg_t *)
	u""" initialize job descriptor with default values
	:param TYPE NAME: USE

	:returns: user defined job descriptor
	:rtype: job_desc_msg
	"""


cdef extern int slurm_job_will_run (job_desc_msg_t*)
	u""" initialize job descriptor with default values
	:param TYPE NAME: USE

	:returns: user defined job descriptor
	:rtype: job_desc_msg
	"""


cdef extern int slurm_sbcast_lookup (uint32_t**)
	u""" initialize job descriptor with default values
	:param TYPE NAME: USE

	:returns: user defined job descriptor
	:rtype: job_desc_msg
	"""


cdef extern void slurm_free_sbcast_cred_msg (job_sbcast_cred_msg_t*)
	u""" initialize job descriptor with default values
	:param TYPE NAME: USE

	:returns: user defined job descriptor
	:rtype: job_desc_msg
	"""


```


