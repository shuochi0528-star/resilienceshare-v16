# Photo triage model

`vision.onnx` is the quantized CLIP ViT-B/32 vision encoder from the model release below. The browser compares image embeddings with normalized hazard prompt and illustration embeddings. The runtime and weights are served with the website. Image data is processed on the device.

- [Xenova CLIP ViT-B/32 ONNX release](https://huggingface.co/Xenova/clip-vit-base-patch32/tree/6b7c523703ae26e39be4b03774966f8571c7f523) and [OpenAI CLIP](https://github.com/openai/CLIP), MIT.
- [ONNX Runtime Web 1.22.0](https://github.com/microsoft/onnxruntime/tree/v1.22.0), MIT.
