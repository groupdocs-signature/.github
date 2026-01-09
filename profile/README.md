<h1 align="center">GroupDocs.Signature</h1>

<p align="center">
  GroupDocs.Signature is an on-premise e-signature API to create, apply, search, verify, and remove digital and electronic signatures across 90+ document and image formats.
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
- Performance and memory optimizations for PDF and Office signing scenarios.
- Enhanced barcode/QR detection, validation, and removal workflows.
- Updated examples for image, text, metadata, and digital certificate signatures.

## Supported Platforms & Repository Groups

### .NET E-Signature API (C#, ASP.NET, WinForms)
Advanced API to sign, verify, search, and remove signatures in PDFs, Office documents, images, and more on .NET Framework and .NET Core.  
- **GroupDocs.Signature-for-.NET**: Core API with digital, barcode/QR, image, text, stamp, metadata, and form-field signatures, plus ready-to-run samples.  
  Repo & examples: https://github.com/groupdocs-signature/GroupDocs.Signature-for-.NET/tree/master/Examples
- **MVC Demo**: ASP.NET MVC e-signature UI sample.  
  Repo: https://github.com/groupdocs-signature/GroupDocs.Signature-for-.NET/tree/master/Demos/MVC
- **Web Forms Demo**: ASP.NET Web Forms e-signature UI sample.  
  Repo: https://github.com/groupdocs-signature/GroupDocs.Signature-for-.NET/tree/master/Demos/WebForms

```csharp
using (var signature = new Signature("document.pdf"))
{
    var options = new ImageSignOptions("signature.png")
    {
        Left = 100,
        Top = 100,
        Width = 200,
        Height = 80
    };
    var result = signature.Sign("signed.pdf", options);
    Console.WriteLine($"Signed with {result.Signatures.Count} signature(s)");
}
```

### Java E-Signature API (Maven, Spring)
Native Java library to apply and verify signatures (digital, barcode/QR, image, text, metadata) across popular formats.  
Repository: https://github.com/groupdocs-signature/GroupDocs.Signature-for-Java

```java
import com.groupdocs.signature.Signature;
import com.groupdocs.signature.domain.signatures.SignResult;
import com.groupdocs.signature.options.sign.ImageSignOptions;

// Sign a PDF with an image signature
Signature signature = new Signature("document.pdf");
ImageSignOptions options = new ImageSignOptions("signature.png");
options.setLeft(100);
options.setTop(100);
options.setWidth(200);
options.setHeight(80);

SignResult result = signature.sign("signed.pdf", options);
System.out.println("Signed with " + result.getSignatures().size() + " signature(s)");
```


### Python via .NET
Integrate signing, verification, and removal workflows into Python automation using the .NET engine.  
Repository: https://github.com/groupdocs-signature/GroupDocs.Signature-for-Python-via-.NET  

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
    print(f"Signed with {len(result.signatures)} signature(s)")
```

### Node.js via Java
Wrap the Java engine to add e-signature flows to Node.js services or scripts.  
Repository: https://github.com/groupdocs-signature/GroupDocs.Signature-for-Node.js-via-Java

```javascript
const groupdocs = require('@groupdocs/groupdocs.signature');

async function run() {
  const signature = new groupdocs.Signature('document.pdf');
  const options = new groupdocs.ImageSignOptions('signature.png');
  options.left = 100;
  options.top = 100;
  options.width = 200;
  options.height = 80;
  const result = await signature.sign('signed.pdf', options);
  console.log(`Signed with ${result.signatures.length} signature(s)`);
}

run().catch(console.error);
```


## Business Use-Cases
- E-sign PDFs, Word, Excel, PowerPoint, and images with legally binding digital certificates.
- Customer onboarding and approvals with image/text signatures in web or desktop apps.
- Compliance and audit trails: verify, validate, and timestamp signatures.
- Batch signing, search, and removal of barcode/QR codes for logistics and labeling.
- Metadata signatures to track document versions and ownership.

## API Key Features & Benefits
- 90+ formats: PDF, DOCX, XLSX, PPTX, images, HTML, ODT/ODS/ODP, TXT/RTF/CSV.
- Signature types: digital (X.509/PKCS#7), image, text, barcode, QR, stamp, metadata, form-field.
- Verify and validate signatures; search and remove existing signatures.
- Certificate support: RSA/DSA/ECDSA, timestamps, and chain validation.
- Positioning & appearance: fonts, colors, alignment, backgrounds, and sizing.
- Security: password-protected documents, PDF/A compatibility, audit-friendly outputs.

## Getting Started
- .NET: `Install-Package GroupDocs.Signature` or `dotnet add package GroupDocs.Signature`
- Java: Add the GroupDocs.Signature dependency from Maven Central.
- Run sample projects from the repositories above to sign, verify, search, and remove signatures.

## Technical Support & Resources
- Documentation and tutorials: https://docs.groupdocs.com/signature/
- Free support forum: https://forum.groupdocs.com/c/signature
- Temporary license for full-feature evaluation: https://purchase.groupdocs.com/temporary-license

## Tags
`groupdocs-signature` `digital-signature` `esignature-api` `sign-pdf` `sign-word` `sign-excel` `sign-images` `verify-signature` `remove-signature` `barcode-signature` `qr-code-signature` `metadata-signature` `form-field-signature` `esign-pdf` `esign-document` `signature-sdk` `electronic-signature` `pdf-esign` `sign-docx` `sign-xlsx` `signature-validation` `signature-verification` `audit-trail`
