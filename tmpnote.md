People							Group			
	PeopleId	FirstName	LastName	CardNumber				GroupId	GroupName	
	1	user1		1213				1	HiVi	
	2	user2		1213				2	Group2	
	3	user3		1213				3	Group3	
	4	user4		988						
										
							AccessLevel			
People_Group								AccessLevelID	AccessLevelName	
	PeopleId	GroupId						1	Quyền 1	
	1	1						2	Quyền 2	
	1	2						3	Quyền 3	
	2	3								
	3	1								
										
People_AccessLevel				Result(searchAll)						
	PeopleId	AccessLevelID			PeopleId	FirstName	LastName	CardNumber	GroupName	AccessLevelName
	1	1			1	user1		1213	HiVi, Group2	Quyền 1, Quyền 2, Quyền 3
	1	2			2	user2		1213	Group3	Quyền 2
	1	3			3	user3		1213	HiVi	Quyền 1, Quyền 3
	2	2			4	user4		988		
	3	1								
	3	3								
				Result: với paramGroupIDList='1,2'						
					PeopleId	FirstName	LastName	CardNumber	GroupName	AccessLevelName
					1	user1		1213	HiVi, Group2	Quyền 1, Quyền 2, Quyền 3
					3	user3		1213	HiVi	Quyền 1, Quyền 3
										
PeopleId	FirstName	LastName	CardNumber
1	user1		11
2	user2		12
3	user3		13
4	user4		14
