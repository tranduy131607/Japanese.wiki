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


