https://code.4noobz.net/wpf-mvvm-datatemplateselector/
https://stackoverflow.com/questions/5644392/conditional-list-itemtemplate-or-datatemplate-in-wpf/5644414#5644414
https://www.wpftutorial.net/DataTemplates.html
https://yinyangit.wordpress.com/2011/09/13/wpf-%E2%80%93-data-template-data-trigger-va-template-selector/
http://dotnetpattern.com/wpf-listview-itemtemplateselector
https://www.jerriepelser.com/blog/3-ways-dynamic-data-templates/


-------------------CLick and PreviewMouseLeftDown
https://stackoverflow.com/questions/14103159/previewmouseleftbuttondown-interferes-with-click-selection
----Handle double click
https://stackoverflow.com/questions/46888078/how-can-i-handle-single-and-double-click-events-on-a-listbox-wpf-xaml
https://social.technet.microsoft.com/wiki/contents/articles/46543.wpf-handling-both-click-and-doubleclick-events.aspx
<ListBox x:Name="lbOne" 
         PreviewMouseLeftButtonDown="ListBox_PreviewMouseLeftButtonDown"
         PreviewMouseMove="ListBox_PreviewMouseMove"
         PreviewMouseLeftButtonUp="ListBox_PreviewMouseLeftButtonUp"
         ... />


ListBox dragSource = null;
Point? potentialDragStartPoint = null;

private void ListBox_PreviewMouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    if (potentialDragStartPoint == null)
    {
        ListBox parent = (ListBox)sender;
        potentialDragStartPoint = e.GetPosition(parent);
    }
}

private void ListBox_PreviewMouseLeftButtonUp(object sender, MouseButtonEventArgs e)
{
    potentialDragStartPoint = null;
}

private void ListBox_PreviewMouseMove(object sender, MouseEventArgs e)
{
    if (potentialDragStartPoint == null) { return; }

    ListBox parent = (ListBox)sender;
    var dragPoint = e.GetPosition(parent);

    Vector potentialDragLength = dragPoint - potentialDragStartPoint.Value;
    if (potentialDragLength.Length > 5)
    {
        dragSource = parent;
        object data = GetDataFromListBox(dragSource, potentialDragStartPoint.Value);

        if (data != null)
        {
            DragDrop.DoDragDrop(parent, data, DragDropEffects.Move);
            potentialDragStartPoint = null;
        }
    }
}