\# Shan OCR System



OCR system for Shan Language using CRNN (CNN + BiLSTM) and CTC Loss.



\## Features



\- Automatic line segmentation

\- Shan text recognition

\- Unicode output

\- Batch image processing

\- CRNN + CTC architecture



\## Repository Structure



```

M1/  -> Model Version 1

M2/  -> Model Version 1.1

M3/  -> Model Version 1.2

```



\## Requirements



\- Python 3.x

\- TensorFlow

\- OpenCV

\- NumPy

\- Matplotlib

\- Pillow



\## Research Information



| Item | Information |

|--------|------------|

| Institution | Kasetsart University |

| Faculty | Faculty of Science |

| Department | Computer Science |

| Developer | Seng Murng Nyar Na |

| Year | 2026 |



\## Contact



Please use GitHub Issues for bug reports and questions.



\## Quick Start



1\. Download model files.

2\. Load `shan\_crnn\_model\_v1.2.keras`.

3\. Load `char\_map.json`.

4\. Preprocess image to a height of \*\*54 pixels\*\*.

5\. Run OCR prediction.

6\. Decode output using CTC decoding.



\## Citation



If you use this project in research, please cite the corresponding thesis, publication, or repository.



\## License



MIT License

