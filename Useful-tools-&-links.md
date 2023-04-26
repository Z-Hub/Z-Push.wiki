Here is a list of tools/ressources that can help you debug Z-Push
# Fiddler + EAS Inspector

[Fiddler](http://www.telerik.com/fiddler) is a Mitm proxy that help you inspect, modify, replay http traffic. With the [EAS inspector](https://easinspectorforfiddler.codeplex.com/) extension, you are now fluent in Activesync WBXML.

Fiddler is Windows only but this is really worth launching a VM if you're a Linux guy.

1. Download and install [Fiddler](http://www.telerik.com/fiddler)
2. Download [EAS inspector,](https://easinspectorforfiddler.codeplex.com/) and extract EASInspectorFiddler.dll into "C:\Program Files (x86)\Fiddler2\Inspectors\"
3. Start Fiddler, go into "Tools\Fiddler Options...",

    into "HTTPS" check "Capture HTTPS CONNECTS" and export root certificate

    into "Connections" check "Allow remote computers to connect", and write down "Fiddler listens on port"

4. Import the certificate on your smartphone
5. Configure your smartphone "HTTP proxy" to point to Fiddler
6. Select a request (left panel), select "Inspectors" (right panel), and select "EAS XML" for both request and reply
7. Enjoy!!!
![image](https://user-images.githubusercontent.com/65836048/234497294-d52a597b-8d25-4f06-bb46-d39e150dd2c4.png)

 
# Outlook.com (or any other EAS server)

You always wonder when debugging Z-Push, is it Z-Push or is it the device (or both). Having a "reference" EAS server can be handy.

Outlook.com provides free account with EAS access, add to that Fiddler and you can see what's going wrong with Z-Push or the device.
# MSDN reference documentation

This is not the best documentation ever, but there is a lot of information about each element in EAS protocol.

https://msdn.microsoft.com/en-us/library/ee202197%28v=exchg.80%29.aspx

https://msdn.microsoft.com/en-us/library/cc425499%28v=exchg.80%29.aspx (pdf link)
# 3V4L (test php code on all php versions)

To quickly tests on 150+ versions of php (and hhvm), this site is really handy

https://3v4l.org/