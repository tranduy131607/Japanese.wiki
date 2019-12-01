https://www.c-sharpcorner.com/article/object-to-json-converter/
https://www.tutorialsteacher.com/csharp/csharp-generics
https://www.newtonsoft.com/json/help/html/SerializingJSON.htm
using dictionary to add any custom property to json
https://stackoverflow.com/questions/35175202/newtonsoft-json-serialisation-of-a-dictionary-with-custom-properties
Public Class StatusBody
    Public sessionId As String
    Public status As String

End Class

Public Class ResponseObject(Of T)
    Public Property result_body As T
    Public status_body As StatusBody

    'Sub New(value As T)
    '    result_body = value
    'End Sub

    Public Overrides Function ToString() As String
        Return JsonConvert.SerializeObject(Me)
    End Function
End Class



Public Class AlarmResultResponseMain
    Inherits ResponseObject(Of AlarmResultBody)

    'Sub New(value As AlarmResultBody)
    '    result_body = value
    'End Sub

   'Public Function ToJson() As String
    '    Return JsonConvert.SerializeObject(Me)
    'End Function

End Class

Public Class AlarmResultBody
    Public cameraId As String
    Public systemId As String
    Public detail As Thumbnail()

End Class

Public Class Thumbnail
    Public thumnailId As String
    Public thumnailBase64 As String
    Public thumbnailWidth As String
    Public thumbnailHight As String
End Class


Module Program
    Private Sub ConvertOjectToJson()
        Dim alarmResult As New AlarmResultResponseMain()
        alarmResult.status_body = New StatusBody()
        alarmResult.status_body.sessionId = Guid.NewGuid().ToString()
        alarmResult.status_body.status = "true"

        Dim resultBody As AlarmResultBody = New AlarmResultBody()
        resultBody.cameraId = Guid.NewGuid().ToString()
        resultBody.systemId = Guid.NewGuid().ToString()
        Dim thumbList As New List(Of Thumbnail)

        Dim thumb1 As New Thumbnail
        thumb1.thumnailId = Guid.NewGuid().ToString()
        thumb1.thumnailBase64 = "dafasfafasdfasdfasdfasdfasf"
        thumb1.thumbnailWidth = "25"
        thumb1.thumbnailHight = "25"

        Dim thumb2 As New Thumbnail
        thumb2.thumnailId = Guid.NewGuid().ToString()
        thumb2.thumnailBase64 = "dafasfafasdfasdfasdfasdfasf"
        thumb2.thumbnailWidth = "25"
        thumb2.thumbnailHight = "25"

        thumbList.Add(thumb1)
        thumbList.Add(thumb2)
        resultBody.detail = thumbList.ToArray()
        alarmResult.result_body = resultBody

        Dim str As String = JsonConvert.SerializeObject(alarmResult)
        Dim obj As AlarmResultResponseMain = JsonConvert.DeserializeObject(Of AlarmResultResponseMain)(str)
        Dim b As Integer = 0
        Dim tmpResultBody As AlarmResultBody = CType(obj.result_body, AlarmResultBody)

        Dim c As Integer = 0
    End Sub
    Sub Main(args As String())
        Console.WriteLine("Hello World!")
        ConvertOjectToJson()
    End Sub
End Module



Public Class ResponseObject(Of T)
    Private jsonSetting As JsonSerializerSettings = New JsonSerializerSettings() With {
                                                        .NullValueHandling = NullValueHandling.Ignore,
                                                        .MissingMemberHandling = MissingMemberHandling.Error
                                                    }
    <JsonProperty(PropertyName:="result_body")>
    Public Property ResultBody As T
    <JsonProperty(PropertyName:="status_body")>
    Public Property StatusBody As StatusBody

    'Sub New(value As T)
    '    result_body = value
    'End Sub

    Public Overridable Function ToJson() As String
        Return JsonConvert.SerializeObject(Me, jsonSetting)
    End Function

End Class

Public Class JsonConvertUtils(Of T)
    Public Function DeserializeObject(jsonStr As String) As T
        Return JsonConvert.DeserializeObject(Of T)(jsonStr,
                                                   New JsonSerializerSettings() With {
                                                        .MissingMemberHandling = MissingMemberHandling.Error
                                                    })
    End Function

    Public Function SerializeObject(obj As T) As String

        Dim jsonSetting As JsonSerializerSettings = New JsonSerializerSettings() With {
                                                        .NullValueHandling = NullValueHandling.Ignore,
                                                        .MissingMemberHandling = MissingMemberHandling.Error
                                                    }
        Return JsonConvert.SerializeObject(obj, jsonSetting)
    End Function
End Class