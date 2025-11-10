# Arabic PDF OCR - Searchable PDF

Perform Optical Character Recognition (OCR) on a scanned PDF file containing Arabic text. I use Tesseract OCR to extract text from each page, generate a searchable PDF, and save the OCR text as a separate text file. Can aid in digitizing Arabic text from PDFs and creating searchable documents.

## Requirements

### Python packages
- pdf2image==1.16.3
- pytesseract @ git+https://github.com/madmaze/pytesseract.git@8463b13fbfdc1b17d33f370354e0cd855a9f82e0
- PyPDF2==3.0.1

Install them with:
```bash
pip install -r requirements.txt
```

### Windows system dependencies
1. Install Tesseract OCR for Windows from the UB Mannheim builds (includes the GUI installer and most recent binaries): https://github.com/UB-Mannheim/tesseract/wiki
   - During installation select **Additional language data** and enable Arabic, or manually download `ara.traineddata` from https://github.com/tesseract-ocr/tessdata and copy it into `C:\Program Files\Tesseract-OCR\tessdata\`.
   - Add `C:\Program Files\Tesseract-OCR` to your `PATH` so `tesseract.exe` is discoverable, then restart PowerShell to pick up the change.
2. Install Poppler for Windows by downloading the latest binary release archive: https://github.com/oschwartz10612/poppler-windows/releases/
   - Extract the archive (for example to `C:\opt\poppler`), then add the extracted `bin` folder (for example `C:\opt\poppler\Library\bin`) to your `PATH`.
   - Confirm the installation by running `pdftoppm -h` in a new PowerShell window.

## Input / Output
- Input : `filePath` variable points to your input PDF file.
- Output : A new PDF file with searchable text generated from the OCR results and a text file containing the extracted Arabic text for each page.

## Usage
1. Install the required libraries from `requirements.txt`.
2. Modify the `filePath` variable to point to your input PDF file.
3. Set the path to the Tesseract OCR command in the script if needed by modifying the line:
`pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'`
4. Run the script, and the combined PDF and translated text will be saved in the same directory.

**Example:**
```python
# Set the path to the input PDF file
filePath = '/path/to/your/input.pdf'

# Set the path to the Tesseract OCR command
pytesseract.pytesseract.tesseract_cmd = '/path/to/your/tesseract'

# Run the script
python script.py