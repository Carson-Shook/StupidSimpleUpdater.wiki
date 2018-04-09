The SSUPUpdateManifest (or just Update Manifest) is an xml document that will live in the same directory as your executable and SSUP itself. It by default, it is named `SSUPUpdateManifest.xml`, but it can be named however you would like, so long as it can be referenced in a URL. A typical Update Manifest file will look something like this:

    <?xml version="1.0" encoding="utf-8" ?>
    <Update>
      <X86>
        <Name>Your Program (x86)</Name>
        <CurrentVersion>1.1.0.0</CurrentVersion>
        <PatchNotesUrl>https://example.com/releases/ExamplePatchNotes.rtf</PatchNotesUrl>
        <DownloadUrl>https://example.com/releases/YourApplicationX86.msi</DownloadUrl>
      </X86>
      <X64>
        <Name>Your Program (x64)</Name>
        <CurrentVersion>1.1.0.0</CurrentVersion>
        <PatchNotesUrl>https://example.com/releases/ExamplePatchNotes.rtf</PatchNotesUrl>
        <DownloadUrl>https://example.com/releases/YourApplicationX64.msi</DownloadUrl>
      </X64>
    </Update>

# Update

Only one `<Update>` node should be present in an Update Manifest. It may contain one or many update bundles.

## Update Bundles

An update bundle is a node of a specific name that will be referenced by your SSUPConfig file in the `<BuildType>` node. A bundle can be used to differentiate between builds for specific platforms, or to allow for betas/nightly builds. An update bundle node must be named in accordance with standard xml element rules:

* It _must_ start with an alpha character or an underscore
* It _must not_ start with the letters "XML", "xml", or some variant thereof
* It _must not_ contain spaces
* It _may only_ contain alphas, numerics, hyphens, underscores, and periods
* It _is_ case-sensitive

Each update bundle must contain all of the nodes listed below.

### Name

`<Name>` contains a friendly display name that the user will see in the updater. This can be changed with every update if you desire, as it is not actually tied to any important functionality. It does not need to share the same name as the one listed in the SSUPConfig.

### CurrentVersion

`<CurrentVersion>` contains the fully qualified [File Version](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.fileversioninfo.fileversion?view=netframework-4.5.2) of this release of your application. This means that it must adhere to all of the rules associated with a Windows File Version. For more information on how to set up a valid File Version in your application, please see the associated wiki page.

### PatchNotesUrl

`<PatchNotesUrl>` contains the fully qualified and escaped address of a Rich Text document (.rtf) containing the patch notes for this release. SSUP will attempt to escape the URL in the event that it cannot be correctly parsed. These patch notes may list only the changes in the latest release, or they may be cumulative, covering all releases. In the event that the patch notes cannot be downloaded, the updater will still be able to continue, but an error message will be shown in the patch notes text box. For more information on how patch notes should be formatted, please see the associated wiki page.

### DownloadUrl

`<DownloadUrl>` contains the fully qualified and escaped address of your application's .msi installer. SSUP will attempt to escape the URL in the event that it cannot be correctly parsed. If this value is technically valid but the file it refers to cannot be located, then the user will see an error if they attempt to update.