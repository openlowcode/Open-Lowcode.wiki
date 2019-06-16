This page describes what you need to start with OpenLowcode PDF.

# How to start

## Set-up

You need to download the [package jar](https://github.com/openlowcode/Open-Lowcode/releases/download/PDF-v0.1.0/OpenLowcodePDF-0.1.0.jar), and also dependencies, and integrate it in your project.

The project is dependent from [Apache PDFBox](https://pdfbox.apache.org/). Open Lowcode PDF was built using PDFBox 2.0.7, though it should also work with most recent versions (as of writing, current version is PDFBox2.0.14). Be careful that you will need to also download Apache [Apache commons loggings](http://commons.apache.org/proper/commons-logging/), as this is a dependency of Apache PDF Box.

## Start developing

The best is probably to look at the [sample](https://github.com/openlowcode/Open-Lowcode/blob/master/src/org/openlowcode/samples/pdf/SampleOpenLowcodePDFDocument.java), and modify it. You may also want to review the [javadoc](https://openlowcode.org/javadoc/).