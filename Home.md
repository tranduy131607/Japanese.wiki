https://www.vn.emb-japan.go.jp/files/000563617.pdf

Welcome to the Japanese wiki!
https://nhac.vn/nhung-bai-hat-hay-nhat-cua-richard-clayderman-caD5N?st=soee3AW

This type of CollectionView does not support changes to its SourceCollection from a thread different from the Dispatcher thread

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




CREATE PROCEDURE usp_InsertUpdate_CameraControl_Audit
	@paramAuditUser varchar(255),
	@paramActionId int,
	@paramAuditDetail int,
	@paramCameraId varchar(MAX),
	@paramServerId varchar(255),
	@paramClientIp varchar(255),
	@paramCameraControlType int
AS
BEGIN
	--rlst: Record lastest
	Declare @rlstAuditLogId int
	Declare @rlstActionId int
	Declare @rlstAuditUser varchar(255)	
	Declare @rlstAuditDetail varchar(Max)
	Declare @rlstAuditTime	datetime

	--ControlType=1: Camera Function
	--ControlType=2: PTZ Function	
	--I)Case @paramCameraControlType = 1 Insert New
	IF @paramCameraControlType = 1
		BEGIN
			Insert into AuditLog(AuditUser, ActionId, AuditDetail, AuditTime) 
			values (@paramAuditUser, @paramActionId, @paramAuditDetail, GETDATE()) -- Save audit date with UTC format
		END				
	--II) Case @paramCameraControlType = 2 Insert or update
	ELSE
		BEGIN
			--1. Get latest audit log 		
			Select @rlstAuditLogId = Id,@rlstActionId = ActionId,
					@rlstAuditUser = AuditUser, @rlstAuditDetail = AuditDetail, @rlstAuditTime = AuditTime
			from AuditLog
			where  Id = (	
							select max(Id) from AuditLog
							where AuditUser = @paramAuditUser
								and	ActionId = @paramActionId
								--and CameraId = paramCameraId --extract xml
								--and ServerId = paramServerId --extract xml
								--and ClientId = paramClientIp --extract xml
								and DATEDIFF(minute, AuditTime, @rlstAuditTime)  <= 2 --Minutes < 2
								--and AuditDetail like '%<ControlType>' + @paramCameraControlType +'</ControlType>%'
						)
			--2. If not exist (1) => Insert New
			IF @rlstAuditLogId is not null
				BEGIN
					Insert into AuditLog(AuditUser, ActionId, AuditDetail, AuditTime) 
					values (@paramAuditUser, @paramActionId, @paramAuditDetail, GETDATE()) -- Save audit date with UTC format
				END				
			--3  Else Update audit log by auditId from (1)
			ELSE		
				BEGIN
					-- + append new action to Detail tag
					-- + udate UpdateTime tag
					Update AuditLog
					set	AuditTime = GETDATE(), -- Save audit date with UTC format
						AuditDetail = @paramAuditDetail --Need extract xml to append data with end line
				END
		END
	
END
GO

--like in xml column
--https://docs.microsoft.com/en-us/sql/relational-databases/xml/use-full-text-search-with-xml-columns?view=sql-server-2017
--https://stackoverflow.com/questions/45456329/finding-a-string-in-xml-column-using-sql-server  
--SELECT DATEDIFF(minute,      '2005-12-31 23:59:59.9999999', '2006-01-01 00:00:00.0000000');
Declare @paramCameraControlType varchar(255)
Set @paramCameraControlType = '2'
select '<ControlType>' + @paramCameraControlType +'</ControlType>'
select 'a'+'b'
--Like in xml
--select  Roles from  MyTable where  Roles.value('(/root/role)[1]', 'varchar(max)') like 'StringToSearchFor'
--SELECT * FROM WebPageContent WHERE data.value('(/PageContent/Text)[1]', 'varchar(100)') LIKE 'XYZ%'

--Integer to varchar
--https://www.c-sharpcorner.com/blogs/convert-integer-to-string-in-sql-server
--SELECT CAST(@Number as varchar(10)) as Num1 