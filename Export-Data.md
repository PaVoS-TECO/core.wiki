# Export interaction

It is possible to get different kinds of information and start different processes by using the ExportServlet. All of these are summed up here.
All of these requests are running on the same servlet and differentiated by the "requestType" parameter. The parameters are passed by using GET functionality.

## 1 Start new Export
Starts a new export with the required parameters. For Example:

`pavos-master.teco.edu/APort/ExporterServlet/Query?requestType=newExport&downloadID=SomeAlphanumericID&extension=csv&timeFrame=ASTandardizedTimeFrame&observedProperties=Comma,Separated,Properties&clusters=Comma,Separated,ClusterIDs`

Here the donwloadID is a hashed String from theInformation about the requested export. So if the same export is requested two times, only one export is done and both get to download the same file.

## 2 Get Export Status
Sends a request for the status of the export. For Example:

`pavos-master.teco.edu/APort/ExporterServlet/Query?requestType=getStatus&downloadID=SomeAlphanumericID`

The Server responds with either of the following options:
* true : if the download is ready
* false : if the download is not ready
* error : if an error occured and the export can not be redone
* noID : if there is no export process for that ID

## 3 Do a Download
Tries to download the file for that ID (should only be called once got a positive response from Status). For Example:

`pavos-master.teco.edu/APort/ExporterServlet/Query?requestType=tryDownload&downloadID=SomeAlphanumericID`

Sends the file (zip file), or if not existing or finished sends:
* false : if the download is not ready
* error : if an error occured and the export can not be redone
* noID : if there is no export process for that ID

## 4 Get Extensions
Gives a list of all extensions that are supported by the exporter. For Example:

`pavos-master.teco.edu/APort/ExporterServlet/Query?requestType=getExtensions`

Gives a String looking like "csv,netcdf".