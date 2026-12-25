# Invisible Watermark + AI-Image Detector

**GenAI Mini Project | Copyright, Deepfakes and Watermarking**

This CPU-friendly Google Colab project demonstrates two related ideas:

1. **Invisible digital watermarking** — embed and extract a text watermark using the DWT-DCT method.
2. **AI-image classification** — run a pretrained image-classification model on a real photograph and an AI-generated image.

It also explores whether a watermark can still be recovered after common image transformations.

> **Important limitation:** This is an educational demonstration. A decoded watermark is not legal proof of ownership, and an AI-image detector cannot establish authenticity with certainty. Both watermarking and detector results can fail or be misleading.

## Notebook

Open the notebook in Google Colab:

[Open the Colab notebook](https://colab.research.google.com/drive/1szJDiPc8CZ2QWCJ7YNyP253-CkQCAQrL?usp=sharing)

The notebook is intended to be run from top to bottom in a **CPU runtime**.

## What the project does

### 1. Prepare an image
- Upload an original photograph that you own or have permission to use.
- Convert it to RGB and resize it to 512 × 512 pixels for the demonstration.

### 2. Embed and extract an invisible watermark
- Use the `invisible-watermark` package and its DWT-DCT watermarking approach.
- Embed a short text identifier in the image.
- Attempt to decode the identifier from the watermarked image.
- Compare the original and watermarked images visually.

### 3. Test watermark robustness
Apply image transformations such as:
- Resizing the image (including reducing it to half size and scaling it back).
- JPEG compression at a low quality setting.

After each transformation, attempt to extract the watermark and record whether it survives. The result depends on the image, watermark configuration, and transformation.

### 4. Classify real and AI-generated images
- Provide one real photograph and one AI-generated image.
- Run a pretrained Hugging Face image-classification pipeline.
- Inspect the model's predicted labels and confidence scores.

The classifier is a model-based estimate, not a forensic guarantee.

## Technologies

- Python
- Google Colab
- invisible-watermark
- OpenCV
- Pillow
- NumPy
- Matplotlib
- pandas
- Hugging Face Transformers
- PyTorch

## Run it in Google Colab

1. Open the notebook using the Colab link above.
2. Select **Runtime → Change runtime type → CPU**.
3. Run the dependency-installation cell.
4. Run the remaining cells in order.
5. Upload an original photograph when prompted.
6. Provide the real and AI-generated images for the detection experiment when prompted.
7. Review the watermark extraction, robustness, and classifier outputs.

## Install dependencies locally

Use Python 3.10 or newer where possible:

```bash
pip install -r requirements.txt
```

The notebook also contains a Colab-specific image-upload step. For local execution, replace `google.colab.files.upload()` with a local file path or another upload mechanism.

## Suggested repository layout

```text
invisible-watermark-ai-image-detector/
├── README.md
├── Invisible_Watermark_AI_Image_Detector.ipynb
├── requirements.txt
├── .gitignore
└── docs/
    └── copyright_and_ethics.md
```

## Copyright and responsible use

- Use photographs that you own or are licensed/authorized to use.
- Clearly identify AI-generated examples in demonstrations.
- Do not treat a watermark as conclusive evidence of authorship or ownership.
- Do not treat detector scores as proof that an image is real or AI-generated.
- Respect the copyright, licence terms, and usage conditions of images and pretrained models.

See [docs/copyright_and_ethics.md](docs/copyright_and_ethics.md) for the project's short ethics note.

## Limitations

- Robustness tests cover only selected transformations; they do not represent every real-world editing or distribution process.
- Watermark extraction may fail after compression, resizing, cropping, or other changes.
- The classifier's performance depends on its training data, model design, and the images supplied.
- Results from a small demonstration set should not be generalized to all images.

## Academic note

This repository is a learning demonstration for the topic **Copyright, Deepfakes, and Watermarking**. Add your own experiment screenshots, measured results, image credits, and references before submitting or presenting the project.
