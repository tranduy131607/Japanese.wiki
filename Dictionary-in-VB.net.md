 if (info.LastWriteTime <= DateTime.Now.AddDays(-1))
            {
                info.Delete();
                iCnt += 1;
            }

if(DateTime.Now >= startTime.AddDay(1)) then
     '1. delete log
     '2. update startTime
     startTime = DateTime.Now
end if

 if(creationTime < (DateTime.Now- new TimeSpan(90, 0, 0, 0)))
        {
            fi.Delete();
        }


Imports System
Imports System.Text

Module Program
    Sub Main(args As String())
        Dim camList As List(Of Cam) = New List(Of Cam)
        camList.Add(New Cam(135, "Cam1", 1))
        camList.Add(New Cam(136, "Cam2", 2))
        camList.Add(New Cam(137, "Cam3", 3))

        Dim oldInfor As New StringBuilder
        Dim newInfor As New StringBuilder

        Dim dictionary As New Dictionary(Of String, Integer)
        Dim str As String = "136~0|137~0|135~2|136~3|137~4"
        Dim arr As String() = str.Split("|")
        Dim cam As Cam
        Dim camId As String
        For Each item As String In arr
            Dim tempArr As String() = item.Split("~")
            If tempArr.Length = 2 Then
                camId = tempArr(0)
                cam = camList.Find(Function(p) p.CamId = Convert.ToInt32(camId))
                If cam IsNot Nothing Then
                    If item.Contains("~0") Then
                        dictionary.Add(camId, cam.OptionNumber)
                    Else
                        If dictionary.ContainsKey(camId) Then
                            oldInfor.AppendLine.AppendFormat("{0}: {1}", "Cam Name", camId)
                            oldInfor.AppendLine.AppendFormat("{0}: {1}", "Option Number", dictionary.Item(camId))
                            newInfor.AppendLine.AppendFormat("{0}: {1}", "Cam Name", camId)
                            newInfor.AppendLine.AppendFormat("{0}: {1}", "Option Number", tempArr(1))
                        Else
                            oldInfor.AppendLine.AppendFormat("{0}: {1}", "Cam Name", camId)
                            oldInfor.AppendLine.AppendFormat("{0}: {1}", "Option Number", cam.OptionNumber)
                            newInfor.AppendLine.AppendFormat("{0}: {1}", "Cam Name", camId)
                            newInfor.AppendLine.AppendFormat("{0}: {1}", "Option Number", tempArr(1))
                        End If
                    End If
                    cam.OptionNumber = Convert.ToInt32(tempArr(1))
                End If
            End If
        Next
        Dim a As Integer = 0
        Console.WriteLine("old infor: " & oldInfor.ToString())
        Console.WriteLine("new infor: " & newInfor.ToString())
        Dim b As Integer = 0
    End Sub
    Public Class Cam
        Sub New(camId As Integer, camNam As String, optionNumber As Integer)
            _camId = camId
            _camName = camNam
            _optionNumber = optionNumber
        End Sub
        Private _camId As Integer
        Public Property CamId() As Integer
            Get
                Return _camId
            End Get
            Set(ByVal value As Integer)
                _camId = value
            End Set
        End Property

        Private _camName As String
        Public Property CamName() As String
            Get
                Return _camName
            End Get
            Set(ByVal value As String)
                _camName = value
            End Set
        End Property

        Private _optionNumber As String
        Public Property OptionNumber() As String
            Get
                Return _optionNumber
            End Get
            Set(ByVal value As String)
                _optionNumber = value
            End Set
        End Property
    End Class
End Module



Private Function GetUserNameWithoutDomainName(userName As String) As String
        Dim str As String = ""
        Try
            If Not String.IsNullOrEmpty(userName) Then
                If userName.Contains("\") Then
                    Dim arrStr As String() = userName.Split("\"c)
                    Return arrStr(arrStr.Length - 1)
                ElseIf userName.Contains("/") Then
                    Dim arrStr As String() = userName.Split("/"c)
                    Return arrStr(arrStr.Length - 1)
                Else
                    Return userName
                End If
            End If
        Catch ex As Exception
            Return userName
        End Try
        Return str
    End Function





') Solution1: 
	1. VITypes.CommandCodes.GetFileListsWithinTimeRange
		1.1 Lấy danh sách file trả về cho client để filter luôn giống như client filter(List SP_VideoFile)
		1.2 Create (key,value) then add to dictionary; 
			add startTime and endTime(User select) to each file. 
			save Index of File in List
	2. VITypes.CommandCodes.GetFileListsWithExtraFileInfoWithAudio
		2.1 Search in dictionary with list of SP_VideoFile in dictionary = list of SP_VideoFile from request
		2.2 With each LVCM(Video Core Manager), find Last Frame Index from End Time(User Select) to know when file download completely 'Find First FrameIndex from StartTime (user select)
			and update to value of dictionary
	3. VITypes.CommandCodes.MediaFileAVStreaming
		3.1 Search in dictionary with parameter: User Id, sessionId, clientIp, CameraIDStr and ListFileStr.Contains(FileName) from this request
	    => List Dictionary items
		3.2 Tìm dictionary items để update
			3.2.1 Nếu tất cả các video File trong mỗi dictionary item từ (3.1) đều là Init  (Create new function to get this status)
					thì lấy Dictionary item đầu tiên của (3.1) để update
					3.2.1.1 If currentFrameIndex >= item.value.ClippingEndFrameIndex(from 2.2) 
							or currentFrameIndex < item.value.ClippingEndFrameIndex(from 2.2) - 30
								item.Key.PreviousFile = FileName
								item.value.FileList(index).status = Complete
								item.value.PreviousFrameIndex = currentFrameIndex
								If item.value.IsLastFile = true and item.value.FileList(index).status = Complete then
									'+ Update status of clipping session = Complete
									'+ Delete dictionary item from dictionary
								End If
					3.2.1.2 Else
								If item.value.FileList(index).PreviousFrameIndex = -1 and CurrentFrameIndex >=0 then '? check firstFrameIndex(2.2) vs this first frame  to add condition to compare
									item.value.FileList(index).status = Downloading(From Init to Downloading)
									item.Key.PreviousFile = FileName									
								End if
								item.value.PreviousFrameIndex = currentFrameIndex
								item.value.FileList(index).PreviousReceiveRequestTime = now()
			3.2.2 Nếu tồn tại dictionary item có status = downloading và dictionary item có status = init
					3.2.2.1 For each dictItem in list(3.1)
							if this File in dictItem(item.value.FileList(index).Status = Downloading then
								If currentFrameIndex > previousFrameIndex and Now() - item.value.FileList(index).PreviousReceiveRequestTime < 5s then 'downloading and need check complete status to write log
									'Update this item is downloading
									3.2.2.1.1 If currentFrameIndex >= item.value.ClippingEndFrameIndex(from 2.2) 
											or currentFrameIndex < item.value.ClippingEndFrameIndex(from 2.2) - 30
												item.Key.PreviousFile = FileName
												item.value.FileList(index).status = Complete
												item.value.PreviousFrameIndex = currentFrameIndex
												If item.value.IsLastFile = true and item.value.FileList(index).status = Complete then
													'+ Update status of clipping session = Complete
													'+ Delete dictionary item from dictionary
												End If
									3.2.2.1.2 Else
												item.Key.PreviousFile = FileName
												item.value.FileList(index).status = Downloading
												item.value.PreviousFrameIndex = currentFrameIndex
								Else 'File is cancel
									'Remove this dict item from dictionary
								End If
							else 'dictionary item with init status
								If firstFile then
									if exist previous item dictItem.Status = downloading then 'ignore this is queue item
									else
										If item.value.FileList(index).PreviousFrameIndex = -1 and CurrentFrameIndex >=0 then
											item.value.FileList(index).status = Downloading(From Init to Downloading)
											item.Key.PreviousFile = FileName									
										End if
										item.value.PreviousFrameIndex = currentFrameIndex
										item.value.FileList(index).PreviousReceiveRequestTime = now()
									end if										
								else 'not first file
									if exist previous item dictItem.Status = downloading then 'ignore this is queue item
									else
										If item.value.FileList(index-1).Status = downloading then 'ignore this is queue item
										else
											If item.value.FileList(index).PreviousFrameIndex = -1 and CurrentFrameIndex >=0 then
												item.value.FileList(index).status = Downloading(From Init to Downloading)
												item.Key.PreviousFile = FileName									
											End if
											item.value.PreviousFrameIndex = currentFrameIndex
											item.value.FileList(index).PreviousReceiveRequestTime = now()
										end if
								end if
							end if
') Solution1: 
	1. VITypes.CommandCodes.GetFileListsWithExtraFileInfoWithAudio
		1.1 pass StartTime from client into StrParameter3: => có startTime, endTime(user select) 
		1.2 With each LVCM(Video Core Manager), find Last Frame Index from End Time(User Select) to know when file download completely
			and update to value of dictionary
		1.3 Create (key,value) then add to dictionary; 
			add startTime and endTime(User select) to each file. 
			save Index of File in List
	2. VITypes.CommandCodes.MediaFileAVStreaming
		Same as Solution1 (3)