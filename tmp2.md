https://stackoverflow.com/questions/31211506/how-stuff-and-for-xml-path-work-in-sql-server
http://manhng.com/archive/sql-stuff/

https://www.sqlservergeeks.com/t-sql-paging-stored-procedure/
https://sqlperformance.com/2015/01/t-sql-queries/pagination-with-offset-fetch
https://stackoverflow.com/questions/17803062/pagination-with-the-stored-procedure


USE [Test1]
GO
/****** Object:  Table [dbo].[AccessLevel]    Script Date: 18/04/2019 23:55:19 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[AccessLevel](
	[AccessLevelID] [float] NULL,
	[AccessLevelName] [nvarchar](255) NULL
) ON [PRIMARY]

GO
/****** Object:  Table [dbo].[Groups]    Script Date: 18/04/2019 23:55:19 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Groups](
	[GroupId] [float] NULL,
	[GroupName] [nvarchar](255) NULL
) ON [PRIMARY]

GO
/****** Object:  Table [dbo].[People]    Script Date: 18/04/2019 23:55:19 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[People](
	[PeopleId] [float] NULL,
	[FirstName] [nvarchar](255) NULL,
	[LastName] [nvarchar](255) NULL,
	[CardNumber] [float] NULL
) ON [PRIMARY]

GO
/****** Object:  Table [dbo].[PeopleAccessLevel]    Script Date: 18/04/2019 23:55:19 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[PeopleAccessLevel](
	[PeopleId] [float] NULL,
	[AccessLevelID] [float] NULL
) ON [PRIMARY]

GO
/****** Object:  Table [dbo].[PeopleGroup]    Script Date: 18/04/2019 23:55:19 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[PeopleGroup](
	[PeopleId] [float] NULL,
	[GroupId] [float] NULL
) ON [PRIMARY]

GO


select distinct peopleId, FirstName, LastName, CardNumber , GroupName = STUFF(
                 (SELECT ',' + GroupName FROM Groups join PeopleGroup on groups.GroupId = PeopleGroup.GroupId and PeopleGroup.PeopleId = a.PeopleId  FOR XML PATH ('')), 1, 1, ''
               ) 
from	
	(select p.PeopleId, FirstName, LastName, CardNumber
	from People p
	left join PeopleGroup pg on p.PeopleId = pg.PeopleId
	left join PeopleAccessLevel pal on pal.PeopleId = p.PeopleId
	where exists (
			select PeopleId 
			from PeopleGroup ppg 
			where p.PeopleId = ppg.PeopleId 
				and ppg.GroupId in (1,2,3)
				)
		) a
 

SELECT PeopleId, FirstName,
    GroupName = STUFF(
                 (SELECT ',' + GroupName FROM Groups join PeopleGroup on groups.GroupId = PeopleGroup.GroupId and PeopleGroup.PeopleId = p.PeopleId  FOR XML PATH ('')), 1, 1, ''
               ) 
FROM people p GROUP BY PeopleId,FirstName