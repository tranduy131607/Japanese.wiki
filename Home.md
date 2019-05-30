Welcome to the Japanese wiki!

'MODIFY XML
https://stackoverflow.com/questions/30740433/t-sql-update-xml-element-value-based-on-another-element-value
https://stackoverflow.com/questions/12545964/updating-xml-attributes-with-new-values-in-a-sql-server-2008-table
https://stackoverflow.com/questions/1440666/update-xml-node-value-in-sql-server
https://stackoverflow.com/questions/18132697/sql-server-update-value-xml-node
https://www.mssqltips.com/sqlservertip/2738/examples-of-using-xquery-to-update-xml-data-in-sql-server/
https://docs.microsoft.com/en-us/sql/t-sql/xml/replace-value-of-xml-dml?view=sql-server-2017
https://www.codeproject.com/Questions/1167336/How-to-update-XML-node-value-with-new-value
control type to check log is control or pz
1. Write procedure to update log
2. Check data display on UI and data when export
<cc>
	<ExecutedTime></ExecutedTime>
	<C>
		<ID></ID>
		<Name></Name>
		<IP></IP>
	</C>
	<ServerID></ServerID>
	<ClientIP></ClientIP>
	<Action>ActionName - ExecutedTime</Action>
	<UpdateTime></UpdateTime>
        <ControlType></ControlType>
</cc>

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