

# Image & PDF Text Extractor (In-Browser OCR)

A simple, powerful, and entirely client-side web application for extracting text from images and PDF documents using Tesseract.js. No server is needed—all processing happens directly in your browser, ensuring your data remains private.

*(Feel free to replace this with your own screenshot)*

## ✨ Features

  - **Multi-Format Support**: Extract text from common image formats (PNG, JPG, BMP, etc.) and PDF files.
  - **Client-Side OCR**: All text recognition is performed in the browser. No files are uploaded to any server, guaranteeing user privacy.
  - **PDF Page-by-Page Processing**: For PDF documents, the tool processes each page individually and concatenates the results, clearly marking the page breaks.
  - **Image Preview**: Displays a preview of the selected image before you start the extraction process.
  - **Copy to Clipboard**: Easily copy the full extracted text with a single click.
  - **Responsive Design**: A clean and functional UI built with Tailwind CSS that works on various screen sizes.
  - **Zero Installation**: Runs from a single `index.html` file. No build steps, no dependencies to install.

## 🚀 How to Use

Getting started is incredibly simple:

1.  **Download the File**: Download the `index.html` file from this repository.
2.  **Open in Browser**: Open the `index.html` file in a modern web browser like Chrome, Firefox, or Edge.
3.  **Select a File**: Click the "Choose File" button to select an image or a PDF from your local machine.
4.  **Extract Text**: Click the "Extract Text" button. The process may take a moment, especially for multi-page PDFs, as the OCR models are loaded and run in your browser.
5.  **View and Copy**: The extracted text will appear below. Use the "Copy" button to copy it to your clipboard.

## 🛠️ Tech Stack & Libraries

This project is built as a single-file application without any build tools, leveraging powerful JavaScript libraries delivered via CDN.

  - **[React](https://react.dev/)**: Used for building the user interface declaratively.
  - **[Tesseract.js](https://tesseract.projectnaptha.com/)**: The core OCR engine that recognizes text in images. It's a JavaScript port of the popular Tesseract OCR engine.
  - **[PDF.js](https://mozilla.github.io/pdf.js/)**: A library by Mozilla used to parse and render PDF documents into a format that Tesseract.js can process.
  - **[Tailwind CSS](https://tailwindcss.com/)**: A utility-first CSS framework for rapidly building the UI.
  - **[Babel Standalone](https://babeljs.io/docs/babel-standalone)**: Used to transpile JSX (React's syntax) directly in the browser, eliminating the need for a build step.

## ⚙️ How It Works

The text extraction logic is handled within the `extractText` function and differs based on the file type:

### For Images:

1.  An object URL is created from the selected image file and displayed in an `<img>` tag.
2.  When "Extract Text" is clicked, a `Tesseract.js` worker is created and initialized with the English language model.
3.  The worker's `recognize()` method is called directly on the image URL.
4.  Tesseract.js processes the image and returns the recognized text, which is then displayed on the page.

### For PDFs:

The process is more involved, as OCR engines work on images, not PDF structures directly.

1.  The selected PDF file is read into memory as an `ArrayBuffer`.
2.  **PDF.js** is used to load and parse the PDF data via `pdfjsLib.getDocument()`.
3.  The application iterates through each page of the PDF.
4.  For each page:
    a. A high-resolution viewport is created.
    b. An invisible `<canvas>` element is created in memory with the dimensions of the viewport.
    c. The PDF page is rendered onto this `<canvas>` using `page.render()`. This effectively turns the PDF page into an image.
    d. The **Tesseract.js** worker's `recognize()` method is then called on the `<canvas>` element.
5.  The text from each page is appended to a final string, separated by a `--- Page X ---` marker.
6.  Finally, the worker is terminated to free up browser resources.

## 📜 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE.md) file for details.

## 🙏 Acknowledgements

This project would not be possible without the incredible work done by the teams behind:

  - Tesseract.js
  - PDF.js
  - React
  - Tailwind CSS
