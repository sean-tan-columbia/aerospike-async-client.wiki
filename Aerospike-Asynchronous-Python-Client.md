> 

###  **aerospike-async-client**

aerospike-async-client is a python library for Aerospike asynchronous operations built on the top of Aerospike python API.

###  **Important Links**
* Official site of Aerospike python client: http://www.aerospike.com/docs/client/python/
* Aerospike python client source: https://github.com/aerospike/aerospike-client-python

###  **Usage example**

`records = [Record('key_1', {'bin': 'value_1'}), Record('key_2', {'bin': 'value_2'}), Record('key_3', {'bin': 'value_3'})]
aerospike_client = aerospike_client.AsyncClient([(host_1:port_1), (host_2:port_2)], 'namespace', 'set', 604800)
success_count, failure_records = aerospike_client.put(records)
`

###  **Install**
Just copy it!!!