<h1 align="center">GroupDocs.Signature</h1>

<h3 align="center">E-Signature API for 40+ Document and Image Formats</h3>

<p align="center">
  <strong>GroupDocs.Signature</strong> is an on-premise e-signature API that adds text, image, digital (certificate), barcode, QR code, stamp, form-field and metadata signatures to PDF, Word, Excel, PowerPoint, OpenDocument and image files, and searches, verifies, updates and removes the signatures a document already carries. SDKs for .NET, Java, Node.js and Python.
</p>

[![Product Page](https://img.shields.io/badge/Product%20Page-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.com/signature/)
[![Docs](https://img.shields.io/badge/Docs-2865E0?style=for-the-badge&logo=Hugo&logoColor=white)](https://docs.groupdocs.com/signature/)
[![Demos](https://img.shields.io/badge/Demos-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.app/signature/family)
[![API](https://img.shields.io/badge/API-2865E0?style=for-the-badge&logo=html5&logoColor=white)](https://reference.groupdocs.com/signature/)
[![Blog](https://img.shields.io/badge/Blog-2865E0?style=for-the-badge&logo=WordPress&logoColor=white)](https://blog.groupdocs.com/category/signature/)
[![Search](https://img.shields.io/badge/Search-2865E0?style=for-the-badge&logo=searchengin&logoColor=white)](https://search.groupdocs.com/)
[![Support](https://img.shields.io/badge/Support-2865E0?style=for-the-badge&logo=Discourse&logoColor=white)](https://forum.groupdocs.com/c/signature)
[![Temp License](https://img.shields.io/badge/Temp%20License-2865E0?style=for-the-badge&logo=rocket&logoColor=white)](https://purchase.groupdocs.com/temporary-license)

## Latest Signature News & Updates
* **NEW:** Published [GroupDocs.Signature 26.12.1](https://www.nuget.org/packages/GroupDocs.Signature) for .NET on NuGet: new README for NuGet packages and license fix for Python via .NET. [Release notes](https://releases.groupdocs.com/signature/net/release-notes/2026/groupdocs-signature-for-net-26-12-1-release-notes/). <!-- release-announce:net:26.12.1 -->
* Published [GroupDocs.Signature for Python via .NET 26.12.0](https://pypi.org/project/groupdocs-signature-net/26.12.0/) on PyPI: engine 26.12.1, which accepts Python via .NET licenses, the .NET 10.0.16 runtime embedded, process events, UTF-8 QR code text, the JapanPost barcode, and no libgdiplus on Linux or macOS. [Release notes](https://releases.groupdocs.com/signature/python-net/release-notes/2026/groupdocs-signature-for-python-via-net-26-12-release-notes/).
* Published [GroupDocs.Signature 26.12](https://www.nuget.org/packages/GroupDocs.Signature) for .NET on NuGet: .NET Framework 4.8 support, no libgdiplus required on Linux/macOS and UTF-8 encoding for QR code text; also fixed 16 bugs. [Release notes](https://releases.groupdocs.com/signature/net/release-notes/2026/groupdocs-signature-for-net-26-12-release-notes/) | [Blog post](https://blog.groupdocs.com/signature/groupdocs-signature-for-net-26-12/). <!-- release-announce:net:26.12 -->
* Published [GroupDocs.Signature 26.9](https://www.nuget.org/packages/GroupDocs.Signature/) for .NET on NuGet: expired and not-yet-valid certificates are rejected by default, external resources are not loaded, and PDF signatures use SHA-256 and are verified cryptographically.
* Released [GroupDocs.Signature.Mcp 26.12.1](https://www.nuget.org/packages/GroupDocs.Signature.Mcp): an MCP server that lets AI agents sign and verify documents **locally**. [Get started](https://products.groupdocs.com/signature/mcp/).

## Supported Platforms & Repository Groups

### .NET E-Signature API (C#, ASP.NET, WinForms)
Sign, verify, search, update and remove signatures in PDF, Office, OpenDocument and image files on .NET Framework 4.6.2+ and .NET 6, 8 and 10.
* **[GroupDocs.Signature-for-.NET](https://github.com/groupdocs-signature/GroupDocs.Signature-for-.NET/tree/master/Examples)**: Core API examples for every signature type.
* **[MVC Demo](https://github.com/groupdocs-signature/GroupDocs.Signature-for-.NET/tree/master/Demos/MVC)** and **[Web Forms Demo](https://github.com/groupdocs-signature/GroupDocs.Signature-for-.NET/tree/master/Demos/WebForms)**: e-signature UI samples.

```csharp
using GroupDocs.Signature;
using GroupDocs.Signature.Domain;
using GroupDocs.Signature.Options;

using (var signature = new Signature("document.pdf"))
{
    var options = new ImageSignOptions("signature.png")
    {
        Left = 100,
        Top = 100,
        Width = 200,
        Height = 80
    };
    SignResult result = signature.Sign("signed.pdf", options);
    Console.WriteLine($"Signed with {result.Succeeded.Count} signature(s)");
}
```

### Java E-Signature API (Maven, Spring)
Native Java library to apply and verify digital, barcode, QR code, image, text, stamp and metadata signatures.
* **[GroupDocs.Signature-for-Java](https://github.com/groupdocs-signature/GroupDocs.Signature-for-Java)**: Java examples; the package `com.groupdocs:groupdocs-signature` comes from the [GroupDocs Maven repository](https://releases.groupdocs.com/java/repo/).

```java
import com.groupdocs.signature.Signature;
import com.groupdocs.signature.domain.SignResult;
import com.groupdocs.signature.options.sign.ImageSignOptions;

// Sign a PDF with an image signature
Signature signature = new Signature("document.pdf");
ImageSignOptions options = new ImageSignOptions("signature.png");
options.setLeft(100);
options.setTop(100);
options.setWidth(200);
options.setHeight(80);

SignResult result = signature.sign("signed.pdf", options);
System.out.println("Signed with " + result.getSucceeded().size() + " signature(s)");
signature.dispose();
```

### Node.js E-Signature API (Node.js via Java)
Add e-signature flows to Node.js services and scripts with the Java engine.
* **[GroupDocs.Signature-for-Node.js-via-Java](https://github.com/groupdocs-signature/GroupDocs.Signature-for-Node.js-via-Java)**: Node.js examples; install with `npm install @groupdocs/groupdocs.signature`.

```javascript
const groupdocs = require('@groupdocs/groupdocs.signature');

// Sign a PDF with an image signature
const signature = new groupdocs.Signature('document.pdf');
const options = new groupdocs.ImageSignOptions('signature.png');
options.setLeft(100);
options.setTop(100);
options.setWidth(200);
options.setHeight(80);

const result = signature.sign('signed.pdf', options);
console.log(`Signed with ${result.getSucceeded().size()} signature(s)`);
signature.dispose();
```

### Python E-Signature API (Python via .NET)
A self-contained Python package with the .NET runtime embedded: `pip install groupdocs-signature-net`, Python 3.5 - 3.14.
* **[GroupDocs.Signature-for-Python-via-.NET](https://github.com/groupdocs-signature/GroupDocs.Signature-for-Python-via-.NET)**: Runnable examples for every signature type and operation, with a Dockerfile.
* [PyPI](https://pypi.org/project/groupdocs-signature-net/) | [Docs](https://docs.groupdocs.com/signature/python-net/) | [API Reference](https://reference.groupdocs.com/signature/python-net/) | [Release Notes](https://releases.groupdocs.com/signature/python-net/release-notes/)

```python
from groupdocs.signature import Signature
from groupdocs.signature.options import ImageSignOptions

with Signature("document.pdf") as signature:
    options = ImageSignOptions("signature.png")
    options.left = 100
    options.top = 100
    options.width = 200
    options.height = 80
    result = signature.sign("signed.pdf", options)
    print("Signed with %d signature(s)" % len(result.succeeded))
```

### MCP Server for AI Agents (Claude, Cursor, Copilot)
Let AI agents sign and verify documents through the GroupDocs engine, **locally over MCP**: no uploads, works in evaluation mode out of the box and with your existing license.
* **[GroupDocs.Signature.Mcp](https://github.com/groupdocs-signature/GroupDocs.Signature.Mcp)**: The MCP server: sign with text, QR code, barcode or digital signatures, verify signatures, read QR codes and barcodes.
* **[GroupDocs.Mcp.Installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer)**: Cross-platform installer with per-client registration (Claude Desktop, Claude Code, VS Code, Cursor and more).
* **[GroupDocs.Signature.Mcp.Tests](https://github.com/groupdocs-signature/GroupDocs.Signature.Mcp.Tests)**: Integration suite that verifies every published release.

```bash
# Install and run in one command (.NET 10), then ask your agent:
dnx GroupDocs.Signature.Mcp --yes
```

> "Sign contract.pdf with a QR code containing our order reference."
> "For every PDF in my documents folder, check whether it is digitally signed and still valid."

[Product page](https://products.groupdocs.com/signature/mcp/) | [MCP documentation](https://docs.groupdocs.com/signature/mcp/) | [NuGet](https://www.nuget.org/packages/GroupDocs.Signature.Mcp) | [Docker](https://github.com/orgs/groupdocs-signature/packages/container/package/signature-net-mcp) | [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.groupdocs-signature/groupdocs-signature-mcp) | [All GroupDocs MCP servers](https://docs.groupdocs.com/total/mcp/servers/)

## Business Use-Cases
- E-sign PDFs, Word, Excel, PowerPoint and images with digital certificates.
- Customer onboarding and approvals with image and text signatures in web or desktop apps.
- Compliance and audit trails: search for signatures and verify them.
- Batch signing, search and removal of barcodes and QR codes for logistics and labeling.
- Metadata signatures to track document versions and ownership.

## API Key Features & Benefits
- 40+ formats: PDF, Word (DOC, DOCX, ODT and templates), Excel (XLS, XLSX, ODS and templates), PowerPoint (PPT, PPTX, ODP), and images (PNG, JPG, TIFF, BMP, GIF, SVG, WEBP, PSD and more).
- Signature types: digital (X.509 certificates), image, text, barcode, QR code, stamp, metadata, form-field.
- Search, verify, update and remove existing signatures.
- Positioning and appearance: fonts, colors, alignment, margins, borders, backgrounds and transparency.
- Document and signature previews; password-protected documents.

## Getting Started
- .NET: `dotnet add package GroupDocs.Signature`
- Java: add `com.groupdocs:groupdocs-signature` from the GroupDocs repository, `https://releases.groupdocs.com/java/repo/`
- Node.js: `npm install @groupdocs/groupdocs.signature`
- Python: `pip install groupdocs-signature-net`
- Run the sample projects from the repositories above to sign, verify, search and remove signatures.

## Technical Support & Resources
- Documentation and tutorials: https://docs.groupdocs.com/signature/
- Free support forum: https://forum.groupdocs.com/c/signature
- Temporary license for full-feature evaluation: https://purchase.groupdocs.com/temporary-license

## Tags
`mcp` `mcp-server` `ai-agents` `python` `groupdocs-signature` `digital-signature` `esignature-api` `sign-pdf` `sign-word` `sign-excel` `sign-images` `verify-signature` `remove-signature` `barcode-signature` `qr-code-signature` `metadata-signature` `form-field-signature` `esign-pdf` `esign-document` `signature-sdk` `electronic-signature` `pdf-esign` `sign-docx` `sign-xlsx` `signature-validation` `signature-verification` `audit-trail`
