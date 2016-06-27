to check powershell version

PS C:\> $PSversiontable
(syntax to include "$PSVersionTable.PSVersion" for subvalues with more detail)

Name                           Value
----                           -----
PSVersion                      4.0
WSManStackVersion              3.0
SerializationVersion           1.1.0.1
CLRVersion                     4.0.30319.34014
BuildVersion                   6.3.9600.17400
PSCompatibleVersions           {1.0, 2.0, 3.0, 4.0}
PSRemotingProtocolVersion      2.2



To change powershell version

PS C:\> powershell -version X
(where X is version number wanted)
