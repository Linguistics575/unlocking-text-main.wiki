There are a number of different tools provided to aid in scanning documents, making it difficult to know where to start when given a collection of images and a request to create computer-generated transcripts. These are the best practices learned during the process of scanning the Thomas Cook guidebooks and Travel Journals.

## Review Your Source Documents
You should be starting with a series of scans of the source documents in some format. Most likely, these will be a collection of PDF files. Alternatively, they might be in the form of a single image file per page, possible JPEG, TIFF or PNG images.
* Organize the source files into related areas.
- Gather the PDF files into directories with related documents, preferably ones you will want to scan at the same time.
- Gather the other image files into a directory for each document, so that all pages for one document are in one directory.

* Review the images for content and quality. Make notes of possible issues.
- Look for hand-written annotations or underlining (these often interfere with scanning)
- Check for sudden changes in font style or large amounts of decoration that might confuse the scanning process.
- Note general image quality issues, such as poor lighting, poor focus, images taken at an angle, and so on.

## Experiment On a Few Documents
Extract images of sample pages, focusing mainly on ordinary-looking pages and any of the problem pages that you think might need to be tested. Instructions for extracting a few pages of a PDF file are in the [readme file](https://github.com/Linguistics575/unlocking-text-main/tree/master/util#user-guide) for the `/util` directory. If an image file is in TIFF or PNG format, save a JPEG copy using a standard graphics tool, such as Paint on Windows, Preview on Mac, or ImageMagick on Linux. 

Hand-transcribe a page or two of documents whose quality you want to test. Use pages that look reasonably likely to scan well, that is that don't include uncommon characters, poor image quality, or other unusual issues for the document. Save this as a text file so that you can check the quality of the OCR transcription against your (hopefully) perfect "golden" human transcription of the page.

Put the sample pages into a test directory and run the OCR scanning process on them. Instructions for scanning a collection of JPEG files are in the [technical notes](https://github.com/Linguistics575/unlocking-text-main/tree/master/util/scripts#technical-documentation) for the `util/scripts/` directory.

There are options other than using the automation tools.

On Linux, you can invoke the Tesseract OCR scanner through a user interface by invoking LIOS. See instructions for installing LIOS on your Linux machine [here](http://linuxg.net/how-to-install-lios-linux-intelligent-ocr-solution-1-9-1-on-the-most-popular-linux-systems/) if you do not already have it.

On Mac or Windows, you might consider using ABBYY FineReader. This is a commercial tool that costs money to license, but is quite reliable. It is not as easy to automate as Tesseract, making it less handy for scanning dozens or hundreds of books at one time. Instructions for using FineReader and some supporting tools for the _Egyptian Gazette_ are in the [`util/finereader/`](https://github.com/Linguistics575/unlocking-text-main/tree/master/util/finereader) documentation.

## Check the Transcription Quality
Use the [Word Error Rate (WER)](https://github.com/Linguistics575/unlocking-text-main/tree/master/evaluation/WER) tool to compare a page of the computer-scanned text to your "golden" copy of the same page. A word error rate of 20% or less is probably good enough to work with for analysis purposes. A word error rate of up to 35% might still be possible to work with. 

The WER tool includes the ability to highlight the source of the errors. Check this to verify whether the problems are arising from small errors, such as misidentifying punctuation, or from larger problems recognizing words and characters. Other possible sources of error include foreign words in non-standard alphabets or with diacritic marks, tabular data, footnote marks and similar symbols that can be hard to read, and so on.

If you feel confident that standard text is being read by the OCR system with about a 20% error rate or less, it should be reasonable to scan the entire document.

## Scanning the Whole Document
If you have access to a server machine with HTCondor installed, you can spawn scanning processes for a large number of documents in one sitting. In the case of both PDF files and JPEG images, you will need to put a copy of the source files onto the server. You will need an account on the server and some general knowledge of Unix. 

You can scan a large collection of PDF documents with one command. The process could potentially take days to complete, but the amount of work involved is relatively minor. See the instructions in the [user guide](https://github.com/Linguistics575/unlocking-text-main/tree/master/util/scripts#user-guide) for the `util/scripts/` directory.

To scan all JPEG pages will require running a script for each document, but will take much less time than the PDF scanning.