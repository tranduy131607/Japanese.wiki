https://www.c-sharpcorner.com/article/object-to-json-converter/
https://www.tutorialsteacher.com/csharp/csharp-generics
https://www.newtonsoft.com/json/help/html/SerializingJSON.htm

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
End Class


Public Class AlarmResultResponseMain
    Inherits ResponseObject(Of AlarmResultBody)

    'Sub New(value As AlarmResultBody)
    '    result_body = value
    'End Sub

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
