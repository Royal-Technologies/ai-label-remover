# AI Label Remover

A privacy-first, browser-based tool for removing AI-related and camera metadata from images.

**AI Label Remover** processes images locally in your browser and creates a clean copy without sending the original files to a server.

[Live Demo](https://royal-technologies.github.io/ai-label-remover/) · [GitHub Repository](https://github.com/Royal-Technologies/ai-label-remover)

---

## What is AI Label Remover?

AI Label Remover is a lightweight, client-side image metadata cleaning tool designed to remove metadata that may identify how an image was created, edited, or processed.

It is useful when you want to create a clean copy of an image before publishing, sharing, archiving, or uploading it to another platform.

The application runs entirely in the browser.

**No server upload. No account. No backend required.**

---

## Features

- Remove image metadata through browser-side re-encoding
- C2PA metadata stripping
- XMP metadata stripping
- EXIF metadata stripping
- IPTC metadata stripping
- Detect and display selected EXIF information before cleaning
- Detect common AI-related software names in EXIF data
- Batch image processing
- Drag and drop upload
- Clipboard paste with `Ctrl + V`
- JPG, PNG and WebP support
- Maximum 20 MB per image
- Adjustable JPEG output quality
- Individual image download
- Download multiple cleaned images as a ZIP archive
- Dark and light mode
- 100% client-side processing
- No image upload to a remote server

---

## How It Works

AI Label Remover does not attempt to edit pixels manually or modify visible content.

Instead, the image is loaded into the browser, rendered onto an HTML Canvas, and exported again using the selected image format and quality.

This process creates a new image representation without carrying over the original metadata in the same way as the source file.

### Processing Flow

```text
Original Image
      |
      v
Read Image in Browser
      |
      v
Inspect Selected EXIF Fields
      |
      v
Render Image to HTML Canvas
      |
      v
Export Clean Image
      |
      v
Download
```

For multiple files:

```text
Multiple Images
      |
      v
Browser-side Processing
      |
      +-- Clean Image 1
      +-- Clean Image 2
      +-- Clean Image 3
      +-- ...
      |
      v
Download Individually
      or
Download All as ZIP
```

---

## Privacy

Privacy is one of the main design goals of this project.

Images are processed locally in the user's browser. The application does not provide a server-side upload mechanism for processing images.

That means:

- Images stay on your device during processing
- No image storage is required
- No account is required
- No API key is required
- No backend server is required

> Your files never need to leave your device.

---

## Supported Image Formats

| Format | Supported |
|---|---|
| JPEG / JPG | Yes |
| PNG | Yes |
| WebP | Yes |

Maximum file size:

```text
20 MB per image
```

---

## Metadata Inspection

Before cleaning an image, the application can inspect selected EXIF fields such as:

- Camera manufacturer
- Camera model
- Original date and time
- Software
- Artist
- Copyright
- Image description
- GPS latitude
- GPS longitude

The application also checks the `Software` EXIF field for common AI-related tool names.

Examples include:

```text
Adobe Firefly
Midjourney
DALL-E
OpenAI
Stable Diffusion
Runway
Bing Image
Ideogram
Leonardo
Imagen
```

This detection is metadata-based. It should not be interpreted as an AI-image detector.

---

## Batch Processing

Multiple images can be added at the same time.

You can use:

- File picker
- Drag and drop
- Clipboard paste

After processing, each image can be downloaded separately.

When multiple images have been cleaned, the application can package them into:

```text
cleaned_images.zip
```

---

## Output Quality

JPEG output quality can be adjusted from:

```text
50% → 100%
```

The default quality is:

```text
92%
```

The quality control is relevant to JPEG output. PNG and WebP use the browser's canvas export behavior for their respective formats.

---

## Browser Support

AI Label Remover is designed as a modern browser application using standard Web APIs.

It uses technologies such as:

- HTML
- CSS
- JavaScript
- FileReader API
- HTML Canvas API
- Blob API
- Object URLs
- Clipboard API
- Drag and Drop API

No build system or server runtime is required.

---

## Dependencies

The project uses lightweight browser-side libraries.

### EXIFR

Used for reading image EXIF metadata.

```text
exifr 7.1.3
```

### JSZip

Used for creating ZIP archives when downloading multiple cleaned images.

```text
JSZip 3.10.1
```

These dependencies are loaded from jsDelivr in the current web application.

---

## Installation

There is no traditional installation process.

Clone the repository:

```bash
git clone https://github.com/Royal-Technologies/ai-label-remover.git
```

Open the project directory:

```bash
cd ai-label-remover
```

Then open:

```text
index.html
```

in a modern web browser.

You can also deploy the repository to any static hosting provider.

Examples:

- GitHub Pages
- Cloudflare Pages
- Netlify
- Vercel
- Any standard web server

---

## GitHub Pages

The project is suitable for GitHub Pages because it is a static browser application.

Live version:

https://royal-technologies.github.io/ai-label-remover/

No PHP, Node.js, Python, database, or server-side processing is required.

---

## Project Structure

The current project is intentionally simple:

```text
ai-label-remover/
|
+-- index.html
+-- favicon.svg
+-- README.md
```

The main application is contained in:

```text
index.html
```

This includes:

- HTML structure
- CSS
- User interface
- JavaScript processing logic
- Metadata inspection
- Image cleaning
- Download handling
- ZIP generation

---

## Technical Architecture

```text
+-------------------------------------+
|           User Browser              |
|                                     |
|  Image Input                        |
|      |                              |
|      v                              |
|  FileReader                         |
|      |                              |
|      +---------------+              |
|      |               |              |
|      v               v              |
|   EXIFR          HTML Canvas       |
|      |               |              |
|      v               v              |
|  Metadata        Re-encoding        |
|  Inspection          |              |
|                      v              |
|                 Clean Blob          |
|                      |              |
|              +-------+--------+     |
|              |                |     |
|              v                v     |
|        Single Download    JSZip     |
|                              |      |
|                              v      |
|                         ZIP Download|
+-------------------------------------+
```

---

## Important Technical Limitation

AI Label Remover is primarily a **metadata cleaning tool**.

It should not be confused with tools that perform:

- AI-image detection
- AI watermark detection
- Invisible watermark removal
- Pixel-level watermark removal
- Content provenance verification
- Generative-image reconstruction

In particular, removing metadata does not necessarily remove every possible form of invisible or embedded provenance signal.

The project currently focuses on creating a clean browser-generated image representation without the original metadata.

---

## What It Does Not Do

AI Label Remover does not:

- Modify the visible composition of an image
- Remove logos or visible watermarks from pixels
- Detect whether an image was actually generated by AI
- Guarantee removal of every possible provenance mechanism
- Bypass authentication or access controls
- Upload images to a processing server

---

## Use Cases

AI Label Remover can be useful for:

- Privacy-conscious image sharing
- Removing camera EXIF information
- Removing GPS metadata
- Cleaning exported images
- Preparing images for publishing
- Removing software-related metadata
- Batch metadata cleaning
- Creating metadata-free image copies
- Local/offline image processing

---

## Security and Privacy Model

The application is intentionally designed around local processing.

```text
User Image
   |
   v
Browser Memory
   |
   v
Canvas Processing
   |
   v
Clean Image Blob
   |
   v
User Download
```

There is no application-specific server upload step in the current implementation.

For highly sensitive material, users should still consider their browser environment, extensions, operating system, and other software running on the device.

---

## Contributing

Contributions are welcome.

If you want to improve the project:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test the application in modern browsers
5. Commit your changes
6. Open a pull request

Example:

```bash
git checkout -b feature/improvement
git add .
git commit -m "Improve image processing"
git push origin feature/improvement
```

Then create a Pull Request on GitHub.

---

## Ideas for Future Versions

Potential improvements include:

- Additional metadata inspection
- More image formats
- Better metadata verification
- Before/after metadata comparison
- Progressive batch processing
- Web Worker based processing
- PWA support
- Offline installation
- Better WebP handling
- AVIF support
- Metadata cleaning reports
- Drag-and-drop folder processing
- Optional preservation controls for selected metadata

---

## License

See the repository license file for the applicable license terms.

---

## Author

Developed by **Royal Technologies**

Website: https://www.royaltechbd.com/

GitHub: https://github.com/Royal-Technologies

---

## Disclaimer

AI Label Remover is provided as an open-source utility for legitimate privacy, metadata-cleaning, and image-processing purposes.

Users are responsible for ensuring that their use of the software complies with applicable laws, platform policies, intellectual property rights, and content provenance requirements.

Removing metadata does not change the underlying ownership or copyright of an image.

---

## Keywords

```text
AI Label Remover
AI metadata remover
AI image metadata remover
C2PA remover
C2PA metadata remover
EXIF remover
XMP remover
IPTC remover
image metadata cleaner
AI image metadata
AI image privacy
image privacy tool
browser image cleaner
offline image metadata remover
client-side image processing
JavaScript image metadata remover
privacy-first image tool
AI provenance metadata
AI label cleaner
```

---

## Star the Project

If this project is useful to you, consider giving it a star on GitHub.

It helps the project get discovered by other developers and users interested in browser-based privacy and image metadata tools.

**Royal Technologies · Open Source · Browser-Based · Privacy First**
