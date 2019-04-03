Building this project requires the following to be installed on your computer.  It was originally developed in a Microsoft Windows environment, but if you can get these prerequisites (or their equivalents) to run in Mac or Linux, then that could work too.
* [Visual Studio 2017](https://visualstudio.microsoft.com) or later (Community
  edition is free for open source projects!)
* Microsoft .NET Framework 4.7.2 - If Visual Studio is already installed but the
  correct framework is not, run the Visual Studio Installer, navigate to
  *Individual Components* and select the appropriate framework.
* [Keysight IO Libraries Suite](https://www.keysight.com/en/pd-1985909/io-libraries-suite)
  - VISA drivers necessary to communicate with Keysight/Agilent instruments.
  - The plan is to eventually replace the Keysight libraries with a generic VISA driver (i.e. the [Kelary NuGet package](https://www.nuget.org/packages/Kelary.Ivi.Visa/)), so users and developers don't have to do a third-party installation to get this project to build.
  - The National Instruments VISA drivers may, in theory, allow this project to build.  But that hasn't been tested.
* [Keysight Command Expert](https://www.keysight.com/en/pd-2036130/command-expert)
  - used to install necessary Agilent dll.  See included help file for  instructions to install dependencies for specific instruments.
  - Like the Libraries Suite above, the plan is to replace this with a custom SCPI class or two and eliminate this requirement.