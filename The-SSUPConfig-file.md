The SSUPConfig is an xml document that will live in the same directory as your executable and SSUP itself. It must be named `SSUPConfig.xml`
A typical SSUPConfig.xml file will look something like this:

    <?xml version="1.0" encoding="utf-8" ?>
    <Config>
      <BuildType>X64</BuildType>
      <Name>YourExecutableName</Name>
      <CheckFrequency>Daily</CheckFrequency>
      <Url>https://example.com/releases/SSUPUpdateManifest.xml</Url>
    </Config>

## Understanding The <Config>

