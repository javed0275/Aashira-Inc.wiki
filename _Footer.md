 	1. In the event of a failover the standby route would be activated, and the above regions will switch roles to ensure continuity and functionality.
 	2. All errors will be promptly logged in ServiceNow (SNOW).
 	3. API Gateway makes calls to Lambda in US-West-2.
 	4. API Gateway calls Amazon Connect API to create users in US-West-2. 
 	5. Lambda in US-West-2 communicates with Lambda in US-East-1. 
 	6. API Gateway makes calls to Amazon Connect API to create users in US-East-1. 
