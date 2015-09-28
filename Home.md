# LateX2Spip

Script for translating LateX documents into spip code. It translates text formating such as titles, itemize or math. Advanced lateX graphics such as pgfplot or pstricks are compiled with the system command.

## Usage
`python latex2spip.py input_file.tex output_file`

if output_file is not provided, the output is sent in a new text file "output.spip"

## Requirements
For advanced latex graphics:
* a system installation of latex
* Imagemagik convert