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

## Understanding The Update