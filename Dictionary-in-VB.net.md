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



VideoServerDiagnostics.exe

----Start MonitorPlus 7.5 with download complete
Command Code: GetFileListsWithinTimeRange
Command Code: GetFileListsWithExtraFileInfoWithAudio
Command Code: MediaFileAVStreamingHeaderInfo
Command Code: GetKeyFrameIndex
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: CreateAClipLog
Command Code: LogAuditEvent
----MonitorPlus 7.5 with download complete


----Start MonitorPlus 7.5 with download is cancel by user
Command Code: GetThumbnailAtATime
Command Code: GetThumbnailAtATime
Command Code: GetFileListsWithinTimeRange
Command Code: GetFileListsWithExtraFileInfoWithAudio
Command Code: MediaFileAVStreamingHeaderInfo
Command Code: GetKeyFrameIndex
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
----End MonitorPlus 7.5 with download is cancel by user

----Start MonitorStation Case1

Command Code: MediaFileDownload
Command Code: MediaFileDownload
Command Code: MediaFileDownload
Command Code: MediaFileDownload
Command Code: MediaFileDownload

----Start MonitorStation Case2
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming


----Start WebClient

Command Code: GetFileListsWithinTimeRange
Command Code: GetFileListsWithExtraFileInfo
Command Code: MediaFileAVStreamingHeaderInfo
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming
Command Code: MediaFileAVStreaming


'audit log for playback
WriteAuditLogForPlaybackOnMacIphone(CameraID, FilenameFullpath, isst)


'----------------------------------------
'In Server
'VITypes.CommandCodes.GetFileListsWithinTimeRange
	CommonCMDHeader
		IntParameter1: CameraID
		IntParameter2: Time interval: 1s
		IntParameter3:
		StrParameter1: StartTime (User select)
		StrParameter2: EndTime(User select)
		StrParameter3: 
'VITypes.CommandCodes.GetFileListsWithExtraFileInfoWithAudio
	CommonCMDHeader
		IntParameter1: CameraID
		IntParameter2:
		IntParameter3:
		StrParameter1: List File
		StrParameter2: EndTime(User select) 636978456130000000
		StrParameter3:
'VITypes.CommandCodes.GetKeyFrameIndex
	CommonCMDHeader
		IntParameter1: StartFrameIndex: from startTime (User select)
		IntParameter2: CameraID
		IntParameter3:
		StrParameter1: SingleFile
		StrParameter2: 
		StrParameter3:
'VITypes.CommandCodes.MediaFileAVStreamingHeaderInfo
	CommonCMDHeader
		IntParameter1: CameraID
		IntParameter2:
		IntParameter3:
		StrParameter1: Single File(Each file in List)
		StrParameter2: 
		StrParameter3:
'VITypes.CommandCodes.MediaFileAVStreaming
	CommonCMDHeader
		IntParameter1: StartFrameIndex of File that contains in range StartTime and EndTime (User select) and increase
		IntParameter2: EndFrameIndex: Total Frame of File - 1
		IntParameter3: -1
		StrParameter1: Single File(Each file in List)
		StrParameter2: 
		StrParameter3: CameraID & Total Frame   "1388632409;9571;0"
	
'VITypes.CommandCodes.CreateAClipLog
		CommonCMDHeader
		IntParameter1: 
		IntParameter2: 
		IntParameter3: 
		StrParameter1: StartTime(User select)
		StrParameter2: EndTime(User Select)
		StrParameter3: CameraID
		
		
'*****---------------------------------------------------
SessionID: 7825458669250886656
'In MonitorPlus   12:58:42 => 14:00:00
'VITypes.CommandCodes.GetFileListsWithinTimeRange
	CommonCMDHeader
		IntParameter1: CameraID
		IntParameter2: Time interval: 1s
		IntParameter3:
		StrParameter1: StartTime (User select)
		StrParameter2: EndTime (User select)
		StrParameter3: 
'VITypes.CommandCodes.GetFileListsWithExtraFileInfoWithAudio
	CommonCMDHeader
		IntParameter1: CameraID
		IntParameter2:
		IntParameter3:
		StrParameter1: List File
		StrParameter2: EndTime(User select)
		StrParameter3:
'VITypes.CommandCodes.GetKeyFrameIndex
	CommonCMDHeader
		IntParameter1: StartFrameIndex: from startTime (User select)
		IntParameter2: CameraID
		IntParameter3:
		StrParameter1: SingleFile
		StrParameter2: 
		StrParameter3:
'VITypes.CommandCodes.MediaFileAVStreamingHeaderInfo
	CommonCMDHeader
		IntParameter1: CameraID
		IntParameter2:
		IntParameter3:
		StrParameter1: Single File(Each file in List)
		StrParameter2: 
		StrParameter3:
'VITypes.CommandCodes.MediaFileAVStreaming
	CommonCMDHeader
		IntParameter1: StartFrameIndex of File that contains in range StartTime and EndTime (User select) and increase
		IntParameter2: EndFrame: Total Frame of File -1
		IntParameter3: -1
		StrParameter1: Single File(Each file in List)
		StrParameter2:
		StrParameter3: CameraID & Total Frame   "1388632409;9571;0"
	