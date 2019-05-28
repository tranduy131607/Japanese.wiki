Welcome to the Japanese wiki!
<CameraControl>	
	<Camera>
		<ID></ID>
		<Name></Name>
		<IP></IP>
	</Camera>
	<Server>
		<ID></ID>
		<Name></ID>
	</Server>
	<ClientIP></ClientIP>
	<Detail>ActionName - ExecutedTime</Detail>
	<UpdateTime></UpdateTime>
</CameraControl>

condition to check insert or update
https://thoughtbot.com/blog/ordering-within-a-sql-group-by-clause
(1)
	Select Top 1 
	from AuditTrail
	where 	userName = paramUser
			and actionId = paramAuditType(CameraControl)
			and CameraId = paramCameraId
			and ServerId = paramServerId
			and ClientId = paramClientIp
	order by UpdateTime

	select * from AuditTrail
	where Id=(select max(ID) from AuditTrail
			where userName = paramUser
				and actionId = paramAuditType(CameraControl)
				and CameraId = paramCameraId
				and ServerId = paramServerId
				and ClientId = paramClientIp
			);
  --Test select max id with username
(2) If not exist (1) => Insert New
	Else 	
		(2.1) 	Compare UpdateTime from record at (1) with paramExecuteTime
		(2.2) 	If (2.1) <= 5 minutes
					=> (2.2.1) Update audit log 
									+ append new action to Detail tag
									+ update UpdateTime tag
				Else
					=> (2.2.2) Insert new audit log