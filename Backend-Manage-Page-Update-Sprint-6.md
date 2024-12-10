# Backend Manage Page Update Sprint 6
## Task Summary

**Task Name**: Backend - ManagePage : Upload [#107], ManagePage : Delete[#108], ManagePage : Download [#109], ManagePage : LoadDocuments [#110], ManagePage [#146].

**Task Assignee**: Karl Nathan Rosales, Rayver Punzalan

**Iteration**: Sixth Iteration

**Approved By**: Jan Paul Andre Victoria

**Date Started**: December 4, 2024

**Date Ended**: December 6, 2024

**Brief Description**: 
- Upload
> - Upload document button click event.
> - Open file dialog to select a file.
> - Filter for any type of file.
> - Call the UploadDocument method from DocumentService.
> - Reload the document list and update the DataGrid.
> - update the DataGrid with the newly uploaded document.
- Delete
> - Delete document button click event.
> - Call the DeleteDocument method from DocumentService.
> - Reload the document list.
- Download
> - Download document button click event.
> - Ask the user to choose a download location.
> - Call the DownloadDocument method from DocumentService.
- Load Documents
> - Reload the list of documents (this method is called after upload/delete).
> - Set the ItemsSource of the DataGrid.
> - Refresh DataGrid after loading.
> - SelectionChanged event handler for the DataGrid.
- UI Updates (Backend)
> - Removed embedded file operation logic, delegating it to the DocumentService.
> - Simplified the UI to ensure better responsiveness during file uploads and deletions.
> - Improved user feedback for file-related actions, such as progress indicators and error handling.