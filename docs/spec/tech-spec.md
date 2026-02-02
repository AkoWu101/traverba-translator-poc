# Technical Specification Document

## Traverba Translator - POC Flutter Application

**Version:** 1.0
**Status:** Draft
**Last Updated:** 2026-02-02

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [System Overview](#2-system-overview)
3. [Functional Requirements](#3-functional-requirements)
4. [Technical Architecture](#4-technical-architecture)
5. [AI Model Integration](#5-ai-model-integration)
6. [Supported Languages Matrix](#6-supported-languages-matrix)
7. [UI/UX Specifications](#7-uiux-specifications)
8. [Non-Functional Requirements](#8-non-functional-requirements)
9. [Risk Analysis (FMEA)](#9-risk-analysis-fmea)
10. [Future Considerations](#10-future-considerations)
- [Appendix A: Technology Stack Summary](#appendix-a-technology-stack-summary)
- [Appendix B: Glossary](#appendix-b-glossary)
- [Appendix C: Pre-Development Checklist](#appendix-c-pre-development-checklist)

---

## 1. Introduction

### 1.1 Purpose and Scope

This document provides the technical specification for the Traverba Translator Proof of Concept (POC) application. Traverba Translator is an offline-first mobile translation application built with Flutter, targeting both iOS and Android platforms. The application leverages on-device AI models to provide low-latency, high-performance translation capabilities without requiring network connectivity.

### 1.2 Definitions and Acronyms

| Term | Definition |
|------|------------|
| ASR | Automatic Speech Recognition |
| OCR | Optical Character Recognition |
| VAD | Voice Activity Detection |
| NMT | Neural Machine Translation |
| POC | Proof of Concept |
| ExecuTorch | PyTorch's on-device inference framework |

### 1.3 References

| Reference | URL |
|-----------|-----|
| ExecuTorch | https://github.com/pytorch/executorch |
| executorch_flutter | https://pub.dev/packages/executorch_flutter/versions/0.3.0 |
| Fun-ASR | https://github.com/FunAudioLLM/Fun-ASR |
| PaddleOCR-VL-1.5 | https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.5 |
| HY-MT1.5-1.8B | https://huggingface.co/tencent/HY-MT1.5-1.8B |
| Silero-VAD | https://github.com/snakers4/silero-vad |

---

## 2. System Overview

### 2.1 High-Level Architecture

```mermaid
graph TB
    subgraph App["Traverba Translator App"]
        subgraph UI["Flutter UI Layer"]
            OCR_Screen["OCR Demo Screen"]
            Conv_Screen["Conversation Demo Screen"]
        end

        subgraph BLoC["BLoC State Management"]
            OCR_BLoC["OCR BLoC"]
            Conv_BLoC["Conversation BLoC"]
        end

        subgraph Domain["Domain Layer"]
            OCR_UC["OCR Use Cases"]
            Conv_UC["Conversation Use Cases"]
        end

        subgraph Native["Model Service (executorch_flutter)"]
            subgraph ExecuTorch["ExecuTorch Runtime"]
                VAD["Silero VAD 6.2"]
                ASR["Fun-ASR Nano"]
                OCR["PaddleOCR VL-1.5"]
                MT["HY-MT 1.5-1.8B"]
            end
        end
    end

    OCR_Screen --> OCR_BLoC
    Conv_Screen --> Conv_BLoC
    OCR_BLoC --> OCR_UC
    Conv_BLoC --> Conv_UC
    OCR_UC --> Native
    Conv_UC --> Native
```

### 2.2 Offline-First Design Philosophy

The application is designed to operate entirely offline:

- **No Network Dependency**: All AI models run locally on the device
- **Model Bundling**: Models are bundled with the application or downloaded once for offline use
- **Local Processing**: All speech recognition, OCR, and translation occur on-device
- **Privacy-Preserving**: User data never leaves the device

### 2.3 Platform Targets

| Platform | Minimum Version | Target Version |
|----------|-----------------|----------------|
| iOS | 13.0+ | 17.0 |
| Android | 6.0 (API 23)+ | 14 (API 34) |

**Note**: Minimum versions are based on `executorch_flutter` package requirements (iOS 13.0+, Android API 23+).

---

## 3. Functional Requirements

### FR-001: Main Navigation

**Description**: The application shall provide a main menu with two distinct demo options.

**Acceptance Criteria**:
- Display two menu items on app launch: "OCR Demo" and "Conversation Demo"
- Each menu item navigates to its respective feature screen
- Clear visual distinction between options

### FR-002: OCR Demo Workflow

**Description**: The OCR Demo allows users to extract and translate text from images.

**Workflow**:
```mermaid
flowchart LR
    A["Select Target Language"] --> B["Upload Image"]
    B --> C["OCR Text Extraction"]
    C --> D["Translate Text"]
    D --> E["Display Overlay"]
```

**Acceptance Criteria**:
- User can select target translation language from supported list
- User can upload/capture image from device
- PaddleOCR-VL-1.5 extracts text with position data
- HY-MT1.5-1.8B translates extracted text
- Translation overlay displays on image with white background
- Overlay positions correspond to original text positions

### FR-003: Conversation Demo Workflow

**Description**: The Conversation Demo enables real-time voice-to-voice translation between two languages.

**Workflow**:
```mermaid
flowchart TB
    A["Select Languages\n(A ↔ B)"] --> B["Press & Hold Record"]

    subgraph Recording["Recording Session"]
        B --> C["VAD Detection\n(Continuous)"]
        C -->|"Collect VAD\nSegments"| C
    end

    C -->|"Release Button\n(All Segments)"| D["ASR Processing"]

    D --> E["Display Transcript"]
    D --> F["Translate Text"]

    E --> G["Update History List"]
    F --> G
```

**Acceptance Criteria**:
- User can select two different languages for conversation
- Toggle button switches input language for recognition
- Press-and-hold button records voice input
- Silero-VAD continuously detects voice activity during recording, collecting all segments
- On button release, all VAD segments are passed to Fun-ASR-Nano-2512 for transcription
- After ASR completes, transcript display and translation (HY-MT1.5-1.8B) execute in parallel
- History list updates once both transcript and translation are ready
- Top section shows conversation history
- Bottom section contains control panel (record button, language toggles)

### FR-004: Language Selection with Validation

**Description**: Language selection must be restricted to supported language intersections.

**Acceptance Criteria**:
- OCR Demo: Only languages supported by both PaddleOCR-VL-1.5 AND HY-MT1.5-1.8B
- Conversation Demo: Only languages supported by both Fun-ASR-Nano-2512 AND HY-MT1.5-1.8B
- Invalid language combinations are prevented at selection time

---

## 4. Technical Architecture

### 4.1 Flutter App Architecture

The application follows Clean Architecture principles with BLoC pattern for state management.

```
lib/
├── core/
│   ├── constants/
│   ├── errors/
│   ├── utils/
│   └── services/
│       └── model_service.dart
├── features/
│   ├── home/
│   │   ├── presentation/
│   │   │   ├── bloc/
│   │   │   ├── pages/
│   │   │   └── widgets/
│   │   └── domain/
│   ├── ocr_demo/
│   │   ├── data/
│   │   │   ├── models/
│   │   │   ├── repositories/
│   │   │   └── datasources/
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   ├── repositories/
│   │   │   └── usecases/
│   │   └── presentation/
│   │       ├── bloc/
│   │       ├── pages/
│   │       └── widgets/
│   └── conversation_demo/
│       ├── data/
│       ├── domain/
│       └── presentation/
├── injection_container.dart
└── main.dart
```

### 4.2 ExecuTorch Integration via executorch_flutter

The application uses the `executorch_flutter` package (v0.3.0) for on-device ML inference, eliminating the need for custom platform channels.

**Package Features**:
- Cross-platform support (iOS, Android, macOS, Windows, Linux, Web)
- Hardware acceleration via XNNPACK, CoreML, MPS, and Vulkan backends
- Async model loading and inference
- Memory-efficient model management

**Model Service Implementation**:

```dart
import 'package:executorch_flutter/executorch_flutter.dart';

class ModelService {
  ExecuTorchModel? _vadModel;
  ExecuTorchModel? _asrModel;
  ExecuTorchModel? _ocrDetModel;  // OCR Detection (DBNet)
  ExecuTorchModel? _ocrRecModel;  // OCR Recognition (CRNN/SVTR)
  ExecuTorchModel? _translationModel;

  /// Safety limit to prevent OOM from KV cache growth
  static const int maxNewTokens = 64;

  /// Load models from assets or file system
  Future<void> loadVADModel() async {
    _vadModel = await ExecuTorchModel.loadFromAsset('assets/models/silero_vad.pte');
  }

  Future<void> loadASRModel() async {
    _asrModel = await ExecuTorchModel.loadFromAsset('assets/models/fun_asr_nano.pte');
  }

  Future<void> loadOCRModels() async {
    // PaddleOCR requires TWO models: Detection + Recognition
    _ocrDetModel = await ExecuTorchModel.loadFromAsset('assets/models/paddle_ocr_det.pte');
    _ocrRecModel = await ExecuTorchModel.loadFromAsset('assets/models/paddle_ocr_rec.pte');
  }

  Future<void> loadTranslationModel() async {
    // Load from app documents directory (downloaded, not bundled)
    _translationModel = await ExecuTorchModel.load('path/to/hy_mt_int4.pte');
  }

  /// Run VAD inference
  Future<List<VadSegment>> runVAD(Uint8List audioData) async {
    final input = TensorData(
      shape: [1, audioData.length],
      dataType: TensorType.float32,
      data: audioData,
    );
    final outputs = await _vadModel!.forward([input]);
    return _parseVadOutput(outputs);
  }

  /// Run ASR inference
  Future<String> runASR(Uint8List audioData, String language) async {
    final input = TensorData(
      shape: [1, audioData.length],
      dataType: TensorType.float32,
      data: audioData,
    );
    final outputs = await _asrModel!.forward([input]);
    return _parseASROutput(outputs);
  }

  /// Run OCR inference (two-stage pipeline)
  Future<OcrResult> runOCR(Uint8List imageData, Size imageSize) async {
    // Stage 1: Detection - find text regions
    final detInput = TensorData(
      shape: [1, 3, 640, 640], // DBNet input size
      dataType: TensorType.float32,
      data: _preprocessForDetection(imageData),
    );
    final detOutputs = await _ocrDetModel!.forward([detInput]);
    final boundingBoxes = _parseDetectionOutput(detOutputs, imageSize);

    // Stage 2: Recognition - extract text from each region
    final results = <TextBlock>[];
    for (final box in boundingBoxes) {
      // Crop and resize each text region
      final croppedImage = _cropAndResize(imageData, imageSize, box);

      final recInput = TensorData(
        shape: [1, 3, 32, 320], // CRNN input size (H=32, W=variable)
        dataType: TensorType.float32,
        data: croppedImage,
      );
      final recOutputs = await _ocrRecModel!.forward([recInput]);
      final text = _parseRecognitionOutput(recOutputs);

      results.add(TextBlock(boundingBox: box, text: text));
    }

    return OcrResult(blocks: results, imageSize: imageSize);
  }

  /// Run translation inference with sequence length limit
  Future<String> runTranslation(String text, String sourceLang, String targetLang) async {
    final tokenizedInput = _tokenize(text, sourceLang, targetLang);
    final input = TensorData(
      shape: [1, tokenizedInput.length],
      dataType: TensorType.int64,
      data: tokenizedInput,
    );

    // Generate with max token limit to prevent OOM from KV cache growth
    final outputs = await _generateWithLimit(input, maxNewTokens);
    return _decodeTranslationOutput(outputs);
  }

  /// Autoregressive generation with token limit (prevents KV cache OOM)
  Future<List<int>> _generateWithLimit(TensorData input, int maxTokens) async {
    List<int> generatedTokens = [];
    var currentInput = input;

    for (int i = 0; i < maxTokens; i++) {
      final outputs = await _translationModel!.forward([currentInput]);
      final nextToken = _getNextToken(outputs);

      if (nextToken == eosTokenId) break; // End of sequence
      generatedTokens.add(nextToken);

      // Update input for next iteration (implementation depends on model)
      currentInput = _appendToken(currentInput, nextToken);
    }

    return generatedTokens;
  }

  /// Dispose models to free memory
  Future<void> disposeFeatureModels() async {
    await _asrModel?.dispose();
    await _ocrDetModel?.dispose();
    await _ocrRecModel?.dispose();
    _asrModel = null;
    _ocrDetModel = null;
    _ocrRecModel = null;
  }

  Future<void> disposeAllModels() async {
    await _vadModel?.dispose();
    await _asrModel?.dispose();
    await _ocrDetModel?.dispose();
    await _ocrRecModel?.dispose();
    await _translationModel?.dispose();
  }
}
```

**Backend Selection**:

```dart
// Query available backends at runtime
final backends = await BackendQuery.availableBackends();

// Prefer hardware acceleration when available
if (backends.contains(Backend.coreml)) {
  // Use CoreML on iOS/macOS
} else if (backends.contains(Backend.mps)) {
  // Use Metal Performance Shaders
} else if (backends.contains(Backend.xnnpack)) {
  // Use XNNPACK (default CPU optimization)
}
```

### 4.3 Model Loading and Lifecycle Management

```mermaid
stateDiagram-v2
    [*] --> AppLaunch

    state "App Launch" as AppLaunch
    state "Loading Core Models\n(VAD, Translation)" as LoadCore
    state "Ready State" as Ready
    state "Loading Feature Models\n(ASR or OCR)" as LoadFeature
    state "Feature Ready" as FeatureReady
    state "Unloading Feature Models" as UnloadFeature
    state "Memory Released" as MemReleased
    state "Releasing All Models" as ReleaseAll
    state "Minimal Memory" as MinMem
    state "Reloading Models" as Reload

    AppLaunch --> LoadCore
    LoadCore --> Ready

    Ready --> LoadFeature: Enter Feature
    LoadFeature --> FeatureReady

    FeatureReady --> UnloadFeature: Exit Feature
    UnloadFeature --> MemReleased
    MemReleased --> Ready

    Ready --> ReleaseAll: App Background
    FeatureReady --> ReleaseAll: App Background
    ReleaseAll --> MinMem

    MinMem --> Reload: App Foreground
    Reload --> Ready
```

### 4.4 Memory Optimization Strategies

| Strategy | Description |
|----------|-------------|
| Lazy Loading | Load models only when entering respective feature |
| Model Unloading | Release models when exiting feature or backgrounding app |
| **INT4 Quantization** | Use INT4 for HY-MT model (~50% reduction vs INT8) - **Critical for stability** |
| INT8 Quantization | Use INT8 for ASR/OCR models (good accuracy/size balance) |
| Memory Mapping | Memory-map model files to reduce RAM footprint |
| Batch Processing | Process audio/images in optimized batch sizes |
| Exclusive Loading | **Never load OCR and MT models simultaneously** if memory constrained |

**Memory Budget Allocation** (Target: <1.5 GB total):

| Component | Allocation |
|-----------|------------|
| Flutter Engine + App | ~200 MB |
| Silero-VAD (always loaded) | ~5 MB |
| HY-MT1.5-1.8B (INT4) | ~900 MB |
| Fun-ASR-Nano OR PaddleOCR | ~100 MB |
| Processing Buffers | ~200 MB |
| **Total** | **~1.4 GB** |

---

## 5. AI Model Integration

### 5.1 Model Specifications

| Model | Size (FP32) | Size (INT8) | Size (INT4) | Purpose | Performance Target |
|-------|-------------|-------------|-------------|---------|-------------------|
| Silero-VAD 6.2 | ~2 MB | ~2 MB | N/A | Voice activity detection | <10ms per frame |
| Fun-ASR-Nano-2512 | ~400 MB | ~100-200 MB | ~50-100 MB | Speech recognition | <500ms for 5s audio |
| PaddleOCR Detection (DBNet) | ~50 MB | ~15-25 MB | N/A | Text region detection | <500ms per image |
| PaddleOCR Recognition (CRNN/SVTR) | ~150 MB | ~35-75 MB | N/A | Text recognition | <1.5s per image |
| HY-MT1.5-1.8B | ~7.2 GB | ~1.8 GB | **~0.9-1.0 GB** | Neural machine translation | <1s per sentence |

**Important: PaddleOCR is a Two-Model Pipeline**

PaddleOCR is not a single model but a **pipeline of two separate models**:

```mermaid
flowchart LR
    A["Input Image"] --> B["Detection Model\n(DBNet)"]
    B --> C["Bounding Boxes"]
    C --> D["Crop & Resize\n(Dart code)"]
    D --> E["Recognition Model\n(CRNN/SVTR)"]
    E --> F["Text Output"]
```

1. **Detection Model (DBNet)**: Takes full image → outputs text region bounding boxes
2. **Recognition Model (CRNN/SVTR)**: Takes cropped text regions → outputs recognized text

This requires exporting **two separate `.pte` files** and implementing the crop/resize logic in Dart between inference calls.

**Implementation Tip for Crop & Resize**:
> Avoid writing raw pixel loops in Dart, as they can be slow for heavy array manipulation.
>
> | Approach | Package | Notes |
> |----------|---------|-------|
> | **Recommended** | [image](https://pub.dev/packages/image) | Optimized for crop/resize operations |
> | Alternative | [flutter_image_compress](https://pub.dev/packages/flutter_image_compress) | Uses native platform APIs, faster |
> | Fallback | C++ via FFI | If Dart adds >100ms latency, perform cropping alongside tokenizer FFI |

**Critical Note on HY-MT1.5-1.8B Memory:**
- A 1.8B parameter model at INT8 requires ~1.8 GB RAM
- iOS aggressively terminates apps using >50% of device RAM (e.g., iPhone 13 with 4GB RAM)
- **Recommendation**: Use **INT4 quantization** to reduce memory footprint to ~0.9-1.0 GB
- INT4 may have slight accuracy degradation; validation testing is required

**Critical Note on HY-MT1.5-1.8B KV Cache:**
- The ~0.9 GB INT4 size is for **static weights only**
- During inference, the model builds a Key-Value (KV) cache that grows with each generated token
- For a 1.8B model, generating 100 tokens can spike memory by **200-400 MB**
- **Recommendation**: Enforce a **maximum sequence length** limit (e.g., `max_new_tokens = 64`) to prevent OOM crashes on long sentences

### 5.2 ExecuTorch Integration Approach

**Model Conversion Pipeline**:
```mermaid
flowchart TB
    A["Original Model\n(PyTorch/PaddlePaddle)"] --> B["Export to ONNX/TorchScript"]
    B --> C["Operator Compatibility\nVerification"]
    C -->|"Pass"| D["Convert to ExecuTorch format\n(.pte)"]
    C -->|"Fail"| C1["Identify unsupported ops\nRefactor or fallback"]
    C1 --> C
    D --> E["Quantization\n(INT4/INT8/FP16)"]
    E --> F["Dry-Run Validation\n(Python ExecuTorch)"]
    F -->|"Pass"| G["Platform-specific optimization"]
    F -->|"Fail"| E
    G --> H["Bundle with application"]
```

**Pre-Development Validation (Critical)**:

Before building the Flutter UI, perform a **"Dry Run" export** to verify model compatibility:

1. Export each model (HY-MT, PaddleOCR, Fun-ASR, Silero-VAD) to `.pte` format
2. Run inference in a minimal Python ExecuTorch environment
3. Verify all operators are supported by target delegates (XNNPACK/CoreML)
4. Document any unsupported operators and mitigation strategies
5. If critical operators fail, evaluate fallback to TFLite or ONNX Runtime

**Runtime Integration**:
1. Initialize ExecuTorch runtime on app startup
2. Load model files from app bundle or local storage
3. Create inference sessions per model
4. Execute inference with input tensors
5. Parse output tensors for application use

### 5.3 Model File Management

| Approach | Pros | Cons |
|----------|------|------|
| **Bundled** | Immediate availability, no download needed | Larger app size, asset size limits |
| **Downloaded** | Smaller initial app size | Requires initial download, storage management |
| **Hybrid** | Core models bundled, optional models downloaded | Complexity in management |

**Platform Asset Constraints**:
- **Android**: Asset file size limit of ~1-2 GB depending on method; large models may require splitting or Play Asset Delivery
- **iOS**: No hard limit, but App Store review may flag excessively large apps (>500 MB)

**Android Asset Compression Warning**:
> **Do NOT place large models in `assets/` folder on Android.**
>
> Android compresses assets by default. When loading a 1GB compressed model, the system must decompress it into RAM during app startup, causing:
> - Extremely slow app launch times
> - Memory spike during decompression (potentially 2x model size)
> - Possible ANR (Application Not Responding) errors
>
> **Solution**: Always use "Download to App Documents Directory" approach for models >50 MB. Load directly from the file system path, not from assets.

**Recommended Approach**: Hybrid with Download-First for Large Models
- **Bundle**: Silero-VAD (~2 MB) - essential for conversation feature, small enough for assets
- **Download on First Use**:
  - Fun-ASR-Nano (~100 MB INT8)
  - PaddleOCR Detection + Recognition (~50 MB + ~40 MB INT8)
  - HY-MT1.5-1.8B (~900 MB INT4) - **must be downloaded**, not bundled

**Download Management**:
- Show download progress UI on first feature access
- Support background download with resume capability
- Verify file integrity via checksum after download
- Store models in app-specific documents directory
- Use `path_provider` package to get platform-appropriate storage path

### 5.4 Text Tokenization & Audio Processing (Critical)

ExecuTorch models (`.pte`) accept **numerical tensors**, not raw strings or audio. Pre-processing and post-processing must be implemented separately from the model inference.

#### 5.4.1 Translation Tokenization (High Risk)

**The Problem**: The `HY-MT1.5-1.8B` model expects tokenized integer sequences as input, not raw text. The tokenizer logic (BPE, SentencePiece, Unigram) is typically implemented in Python and cannot be exported to `.pte`.

**Required Implementation**:

```mermaid
flowchart LR
    A["Raw Text"] --> B["Tokenizer\n(Dart/C++)"]
    B --> C["Token IDs\n(Int64 Tensor)"]
    C --> D["HY-MT Model\n(.pte)"]
    D --> E["Output IDs"]
    E --> F["Detokenizer\n(Dart/C++)"]
    F --> G["Translated Text"]
```

**Implementation Options**:

| Approach | Pros | Cons | Recommendation |
|----------|------|------|----------------|
| Pure Dart BPE | No native dependencies | Performance, complex to implement | For simple tokenizers only |
| SentencePiece FFI | Battle-tested, fast | Requires C++ bridge | **Recommended** for HY-MT |
| Bundled vocab + lookup | Simple implementation | May not match model's tokenizer | Risky |

**Action Items**:
1. Identify tokenizer type used by HY-MT1.5 (likely SentencePiece or custom BPE)
2. Obtain the tokenizer vocabulary file (`.model` or `.vocab`)
3. Implement Dart FFI bindings for `libsentencepiece` or port tokenizer logic to Dart
4. Validate tokenization output matches Python reference implementation

**Example Tokenizer Service**:

```dart
class TokenizerService {
  late final SentencePieceProcessor _processor;

  Future<void> initialize(String modelPath) async {
    _processor = await SentencePieceProcessor.load(modelPath);
  }

  /// Tokenize text for translation model input
  Uint8List tokenize(String text, String sourceLang, String targetLang) {
    // Add language tokens as required by HY-MT format
    final prompt = '<$sourceLang>$text<$targetLang>';
    final tokenIds = _processor.encode(prompt);
    return Int64List.fromList(tokenIds).buffer.asUint8List();
  }

  /// Decode model output back to text
  String detokenize(List<int> tokenIds) {
    return _processor.decode(tokenIds);
  }
}
```

#### 5.4.2 Audio Preprocessing for ASR

**The Problem**: Mobile microphones typically capture audio at 44.1kHz or 48kHz, but `Fun-ASR-Nano` expects **16kHz mono PCM float32** audio.

**Required Processing Pipeline**:

```mermaid
flowchart LR
    A["Mic Input\n(44.1/48kHz)"] --> B["Resample\nto 16kHz"]
    B --> C["Convert to\nMono"]
    C --> D["Normalize to\nFloat32 [-1, 1]"]
    D --> E["VAD Segmentation"]
    E --> F["ASR Model"]
```

**Implementation**:

```dart
class AudioPreprocessor {
  static const int targetSampleRate = 16000;

  /// Resample and normalize audio for ASR
  Float32List preprocess(Uint8List rawAudio, int sourceSampleRate) {
    // 1. Decode PCM bytes to samples
    final samples = _decodePCM(rawAudio);

    // 2. Resample to 16kHz using sinc interpolation
    final resampled = _resample(samples, sourceSampleRate, targetSampleRate);

    // 3. Convert stereo to mono if needed
    final mono = _toMono(resampled);

    // 4. Normalize to [-1.0, 1.0] range
    return _normalize(mono);
  }

  Float32List _resample(Float32List input, int fromRate, int toRate) {
    // Use high-quality resampling (e.g., libsamplerate via FFI)
    // or flutter_sound's built-in resampling
  }
}
```

**Recommended Packages**:
- `flutter_sound` - Audio recording with format options
- `just_audio` - Playback and basic processing
- Custom FFI to `libsamplerate` - High-quality resampling

#### 5.4.3 OCR Image Preprocessing

**Input Requirements**: PaddleOCR typically expects normalized RGB images.

```dart
class ImagePreprocessor {
  /// Prepare image for OCR model
  Float32List preprocess(Uint8List imageBytes, {int targetSize = 640}) {
    // 1. Decode image
    // 2. Resize maintaining aspect ratio
    // 3. Pad to target dimensions
    // 4. Normalize pixel values to [0, 1] or [-1, 1]
    // 5. Convert to CHW format (Channels, Height, Width)
  }
}
```

---

## 6. Supported Languages Matrix

### 6.1 Conversation Demo Languages

Languages supported by the intersection of Fun-ASR-Nano-2512 and HY-MT1.5-1.8B.

| # | Language | Fun-ASR | HY-MT | Supported |
|---|----------|---------|-------|-----------|
| 1 | Arabic | Yes | Yes | **Yes** |
| 2 | Cantonese | Yes | Yes | **Yes** |
| 3 | Chinese | Yes | Yes | **Yes** |
| 4 | Czech | Yes | Yes | **Yes** |
| 5 | Dutch | Yes | Yes | **Yes** |
| 6 | English | Yes | Yes | **Yes** |
| 7 | Filipino | Yes | Yes | **Yes** |
| 8 | Hindi | Yes | Yes | **Yes** |
| 9 | Indonesian | Yes | Yes | **Yes** |
| 10 | Japanese | Yes | Yes | **Yes** |
| 11 | Korean | Yes | Yes | **Yes** |
| 12 | Malay | Yes | Yes | **Yes** |
| 13 | Polish | Yes | Yes | **Yes** |
| 14 | Portuguese | Yes | Yes | **Yes** |
| 15 | Thai | Yes | Yes | **Yes** |
| 16 | Vietnamese | Yes | Yes | **Yes** |

**Total Conversation Demo Languages: 16**

### 6.2 OCR Demo Languages

Languages supported by the intersection of PaddleOCR-VL-1.5 and HY-MT1.5-1.8B.

| # | Language | PaddleOCR | HY-MT | Supported |
|---|----------|-----------|-------|-----------|
| 1 | Arabic | Yes | Yes | **Yes** |
| 2 | Bengali | Yes | Yes | **Yes** |
| 3 | Chinese | Yes | Yes | **Yes** |
| 4 | Czech | Yes | Yes | **Yes** |
| 5 | Dutch | Yes | Yes | **Yes** |
| 6 | English | Yes | Yes | **Yes** |
| 7 | Filipino (Tagalog) | Yes | Yes | **Yes** |
| 8 | French | Yes | Yes | **Yes** |
| 9 | German | Yes | Yes | **Yes** |
| 10 | Hindi | Yes | Yes | **Yes** |
| 11 | Indonesian | Yes | Yes | **Yes** |
| 12 | Italian | Yes | Yes | **Yes** |
| 13 | Japanese | Yes | Yes | **Yes** |
| 14 | Kazakh | Yes | Yes | **Yes** |
| 15 | Korean | Yes | Yes | **Yes** |
| 16 | Malay | Yes | Yes | **Yes** |
| 17 | Marathi | Yes | Yes | **Yes** |
| 18 | Mongolian | Yes | Yes | **Yes** |
| 19 | Persian | Yes | Yes | **Yes** |
| 20 | Polish | Yes | Yes | **Yes** |
| 21 | Portuguese | Yes | Yes | **Yes** |
| 22 | Russian | Yes | Yes | **Yes** |
| 23 | Spanish | Yes | Yes | **Yes** |
| 24 | Tamil | Yes | Yes | **Yes** |
| 25 | Telugu | Yes | Yes | **Yes** |
| 26 | Thai | Yes | Yes | **Yes** |
| 27 | Tibetan | Yes | Yes | **Yes** |
| 28 | Turkish | Yes | Yes | **Yes** |
| 29 | Ukrainian | Yes | Yes | **Yes** |
| 30 | Urdu | Yes | Yes | **Yes** |
| 31 | Uyghur | Yes | Yes | **Yes** |
| 32 | Vietnamese | Yes | Yes | **Yes** |

**Total OCR Demo Languages: 32**

---

## 7. UI/UX Specifications

### 7.1 Home Screen

```
┌─────────────────────────────┐
│      Traverba Translator    │
│                             │
│  ┌───────────────────────┐  │
│  │                       │  │
│  │      OCR Demo         │  │
│  │   [Camera Icon]       │  │
│  │                       │  │
│  └───────────────────────┘  │
│                             │
│  ┌───────────────────────┐  │
│  │                       │  │
│  │   Conversation Demo   │  │
│  │   [Microphone Icon]   │  │
│  │                       │  │
│  └───────────────────────┘  │
│                             │
└─────────────────────────────┘
```

### 7.2 OCR Demo Screen Layout

```
┌─────────────────────────────┐
│ ← OCR Demo     [Language ▼] │
├─────────────────────────────┤
│                             │
│  ┌───────────────────────┐  │
│  │                       │  │
│  │                       │  │
│  │    Image Preview      │  │
│  │    with Translation   │  │
│  │       Overlay         │  │
│  │                       │  │
│  │                       │  │
│  └───────────────────────┘  │
│                             │
│  ┌───────────────────────┐  │
│  │   Upload Image        │  │
│  └───────────────────────┘  │
│                             │
│  ┌───────────────────────┐  │
│  │   Take Photo          │  │
│  └───────────────────────┘  │
│                             │
└─────────────────────────────┘
```

### 7.3 Conversation Demo Screen Layout

```
┌─────────────────────────────┐
│ ← Conversation Demo         │
├─────────────────────────────┤
│                             │
│  ┌───────────────────────┐  │
│  │ [EN] Hello            │  │
│  │ [JA] こんにちは          │  │
│  ├───────────────────────┤  │
│  │ [JA] ありがとう          │  │
│  │ [EN] Thank you        │  │
│  ├───────────────────────┤  │
│  │                       │  │
│  │   History List        │  │
│  │                       │  │
│  └───────────────────────┘  │
│                             │
├─────────────────────────────┤
│  Control Panel              │
│                             │
│  [English ▼]    [Japanese ▼]│
│       ↑              ↑      │
│       └──── [⇄] ────┘       │
│                             │
│         ┌───────┐           │
│         │  🎤   │           │
│         │ Hold  │           │
│         └───────┘           │
└─────────────────────────────┘
```

### 7.4 Translation Overlay Rendering

For OCR Demo, translation overlays must:
- Match the position of original text bounding boxes
- Use white background with appropriate padding
- Use readable font size based on bounding box dimensions
- Handle text wrapping for longer translations
- Support RTL languages (Arabic, Hebrew, Urdu)

```
┌────────────────────────────────────┐
│  Original Image with Overlay       │
│                                    │
│    ┌─────────────────┐             │
│    │ Original Text   │ ← Detected  │
│    └─────────────────┘             │
│    ┌─────────────────┐             │
│    │ █████████████   │ ← Overlay   │
│    │ Translation     │   (white bg)│
│    └─────────────────┘             │
│                                    │
└────────────────────────────────────┘
```

#### Coordinate Mapping (Critical Implementation Detail)

PaddleOCR returns bounding box coordinates relative to the **original image resolution** (e.g., 1920x1080). These must be mapped to **screen logical pixels** for overlay rendering.

```dart
class CoordinateMapper {
  /// Map OCR coordinates to screen coordinates
  Rect mapToScreen({
    required Rect ocrRect,        // From PaddleOCR (image pixels)
    required Size imageSize,       // Original image dimensions
    required Size displaySize,     // Widget display dimensions
    required BoxFit fit,           // How image is fitted
  }) {
    // Calculate scale and offset based on BoxFit
    final FittedSizes fitted = applyBoxFit(fit, imageSize, displaySize);
    final Size sourceSize = fitted.source;
    final Size destinationSize = fitted.destination;

    // Calculate scale factors
    final double scaleX = destinationSize.width / imageSize.width;
    final double scaleY = destinationSize.height / imageSize.height;

    // Calculate offset for centering
    final double offsetX = (displaySize.width - destinationSize.width) / 2;
    final double offsetY = (displaySize.height - destinationSize.height) / 2;

    // Transform coordinates
    return Rect.fromLTWH(
      ocrRect.left * scaleX + offsetX,
      ocrRect.top * scaleY + offsetY,
      ocrRect.width * scaleX,
      ocrRect.height * scaleY,
    );
  }
}
```

**Rendering with CustomPainter**:

```dart
class TranslationOverlayPainter extends CustomPainter {
  final List<OcrTextBlock> blocks;
  final CoordinateMapper mapper;

  @override
  void paint(Canvas canvas, Size size) {
    for (final block in blocks) {
      final screenRect = mapper.mapToScreen(
        ocrRect: block.boundingBox,
        imageSize: block.imageSize,
        displaySize: size,
        fit: BoxFit.contain,
      );

      // Draw white background
      canvas.drawRect(screenRect, Paint()..color = Colors.white);

      // Draw translated text
      final textPainter = TextPainter(
        text: TextSpan(text: block.translatedText),
        textDirection: block.isRTL ? TextDirection.rtl : TextDirection.ltr,
      )..layout(maxWidth: screenRect.width);

      textPainter.paint(canvas, screenRect.topLeft);
    }
  }
}
```

---

## 8. Non-Functional Requirements

### NFR-001: Latency Targets

| Operation | Target Latency | Maximum Acceptable |
|-----------|----------------|-------------------|
| VAD Processing | <10ms per frame | 20ms |
| ASR (5s audio) | <500ms | 1s |
| OCR (standard image) | <2s | 5s |
| Translation (sentence) | <1s | 2s |
| End-to-end conversation | <2s | 3s |
| End-to-end OCR | <5s | 10s |

**Note**: End-to-end conversation latency is calculated as: ASR + max(Display, Translation), since transcript display and translation execute in parallel after ASR completes. VAD runs during recording and does not add to post-recording latency.

### NFR-002: Memory Constraints

| Metric | Target | Maximum | Notes |
|--------|--------|---------|-------|
| Total RAM Usage | <1.5 GB | 2 GB | Critical for iOS stability |
| HY-MT Model (INT4) | ~900 MB | 1.0 GB | INT4 quantization required |
| ASR/OCR Model | ~100 MB | 150 MB | INT8 quantization |
| App Memory (baseline) | <200 MB | 300 MB | Flutter + UI |
| Peak Memory (processing) | <1.4 GB | 1.8 GB | During inference |

**iOS Memory Warning Thresholds** (approximate):
| Device RAM | Warning Threshold | Termination Risk |
|------------|-------------------|------------------|
| 3 GB (iPhone SE) | ~1.2 GB | >1.5 GB |
| 4 GB (iPhone 13) | ~1.6 GB | >2.0 GB |
| 6 GB (iPhone 14 Pro) | ~2.4 GB | >3.0 GB |

**Constraint**: App must remain stable on devices with 4 GB RAM.

### NFR-003: Offline Capability

| Requirement | Description |
|-------------|-------------|
| Network Independence | 100% functional without network after initial setup |
| Model Availability | All required models stored locally |
| No Cloud Dependency | No external API calls required for core functionality |
| Graceful Degradation | Clear user feedback if models unavailable |

### NFR-004: Storage Requirements

| Component | Size (Estimated) |
|-----------|------------------|
| Application Binary | ~50 MB |
| Bundled Models | ~300 MB |
| Downloaded Models | ~2 GB |
| Total Storage | ~2.5 GB |

### NFR-005: Battery Efficiency

| Requirement | Description |
|-------------|-------------|
| Idle Consumption | Minimal background processing when idle |
| Active Processing | Optimize inference for energy efficiency |
| Thermal Management | Throttle processing if device overheats |

---

## 9. Risk Analysis (FMEA)

### Failure Mode and Effects Analysis

| ID | Failure Mode | Cause | Effect | Severity | Likelihood | Detection | RPN | Mitigation |
|----|--------------|-------|--------|----------|------------|-----------|-----|------------|
| R1 | Model loading failure | Corrupted files, insufficient memory | Feature unavailable | High | Medium | Medium | 12 | Integrity checks, retry mechanism, user notification |
| R2 | Memory pressure | Multiple models loaded, large images | App crash or termination | High | Medium | Low | 18 | Aggressive model unloading, memory monitoring, INT4 quantization |
| R3 | Audio permission denied | User rejected permission | Conversation feature unavailable | Medium | Medium | High | 6 | Clear permission explanation, graceful degradation |
| R4 | Poor ASR accuracy | Background noise, accents | Incorrect transcription | Medium | High | Medium | 12 | VAD preprocessing, user correction option |
| R5 | OCR text detection failure | Low quality image, unusual fonts | Missing or incorrect text | Medium | Medium | Medium | 9 | Image quality guidance, manual region selection |
| R6 | Translation quality issues | Rare language pairs, domain-specific text | Inaccurate translations | Medium | Medium | Low | 12 | Quality indicators, alternative translation options |
| R7 | Device overheating | Extended processing | Throttled performance, user discomfort | Low | Low | Medium | 3 | Thermal monitoring, processing limits |
| R8 | Insufficient storage | Large model files | Cannot download models | High | Low | High | 6 | Storage check before download, compression |
| **R9** | **Tokenizer logic missing** | **No Dart/C++ implementation for text processing** | **Cannot feed input to Translation model** | **High** | **High** | **Low** | **20** | **Research Dart bindings for SentencePiece; implement BPE in Dart; validate against Python reference** |
| **R10** | **Unsupported ExecuTorch ops** | **Model uses PyTorch ops not in XNNPACK/CoreML** | **Model conversion fails or runs slowly** | **High** | **Medium** | **Medium** | **15** | **"Dry run" conversion early; fallback to TFLite/ONNX Runtime if ExecuTorch fails** |

**RPN (Risk Priority Number)** = Severity × Likelihood × Detection (scale 1-5 each)

**Highest Priority Risks**:
1. **R9 (RPN: 20)** - Tokenizer implementation is a blocking dependency
2. **R2 (RPN: 18)** - Memory pressure requires INT4 quantization
3. **R10 (RPN: 15)** - ExecuTorch operator compatibility must be validated early

### Mitigation Strategies

**R9 - Tokenizer Logic Missing (Highest RPN: 20)**:
- **Pre-development**: Identify exact tokenizer used by HY-MT1.5 (SentencePiece, BPE, etc.)
- Obtain tokenizer vocabulary files from model repository
- Evaluate existing Dart packages or implement FFI bindings to `libsentencepiece`
- Create validation test suite comparing Dart output to Python reference
- **Fallback**: If pure Dart is too slow, use C++ via FFI

**R2 - Memory Pressure (RPN: 18)**:
- **Mandatory**: Use INT4 quantization for HY-MT1.5-1.8B model
- Implement memory warning observers (iOS `didReceiveMemoryWarning`, Android `onTrimMemory`)
- Never load OCR and Translation models simultaneously
- Use memory-mapped model files where supported
- Implement processing queues to limit concurrent operations

**R10 - Unsupported ExecuTorch Ops (RPN: 15)**:
- Perform "dry run" model conversion within first week of development
- Document all unsupported operators encountered
- Prepare fallback plan: TensorFlow Lite or ONNX Runtime as alternatives
- Consider model architecture modifications if critical ops unsupported

**R1/R4/R6 - Model-Related Failures**:
- Verify model file integrity on load
- Provide user feedback on confidence levels
- Allow user editing/correction of results
- Log failures for analytics

---

## 10. Future Considerations

### 10.1 Model Updates Mechanism

```mermaid
flowchart TB
    subgraph Check["Check for Updates"]
        A1["Compare Versions"] --> A2["Notify User"]
    end

    subgraph Download["Download Delta"]
        B1["Background DL"] --> B2["Resume Support"]
    end

    subgraph Verify["Verify Integrity"]
        C1["Checksum Verify"] --> C2["Apply Update"]
    end

    Check --> Download --> Verify
```

### 10.2 Additional Language Support

**Phase 2 Language Expansion**:
- Conversation: Add support for languages as ASR models improve
- OCR: Extend to full PaddleOCR language set with translation fallbacks
- Consider regional variants (Brazilian Portuguese, Latin American Spanish)

### 10.3 Performance Optimization Roadmap

**POC Requirements** (Must have for initial release):
| Item | Optimization | Requirement |
|------|--------------|-------------|
| P0 | INT4 quantization for HY-MT | Mandatory for memory stability |
| P0 | INT8 quantization for ASR/OCR | Mandatory for reasonable model size |
| P0 | Tokenizer implementation | Blocking dependency |

**Future Optimizations**:
| Phase | Optimization | Expected Improvement |
|-------|--------------|---------------------|
| 1 | GPU acceleration (Metal/NNAPI) | 2-3x inference speedup |
| 2 | Model distillation | 50% size reduction |
| 3 | Streaming ASR | Real-time transcription |
| 4 | Speculative decoding for translation | 40% latency reduction |
| 5 | KV-cache optimization for translation | Reduced memory during decoding |

### 10.4 Feature Roadmap

| Feature | Description | Priority |
|---------|-------------|----------|
| Text-to-Speech | Spoken translation output | High |
| Camera Live OCR | Real-time camera translation | Medium |
| Conversation History | Persistent conversation storage | Medium |
| Custom Vocabulary | User-defined terminology | Low |
| Multi-party Conversation | Support for 3+ participants | Low |

---

## Appendix A: Technology Stack Summary

| Component | Technology | Version | Purpose |
|-----------|------------|---------|---------|
| Framework | Flutter | 3.38+ | Cross-platform UI |
| State Management | BLoC | 8.x | Reactive state handling |
| Model Runtime | executorch_flutter | 0.3.0 | On-device inference via ExecuTorch |
| VAD | Silero-VAD | 6.2 | Voice activity detection |
| ASR | Fun-ASR-Nano-2512 | Latest | Speech recognition |
| OCR Detection | PaddleOCR DBNet | 1.5 | Text region detection |
| OCR Recognition | PaddleOCR CRNN/SVTR | 1.5 | Text recognition |
| Translation | HY-MT1.5-1.8B | 1.5 | Neural machine translation |

---

## Appendix B: Glossary

| Term | Definition |
|------|------------|
| BLoC | Business Logic Component - Flutter state management pattern |
| BPE | Byte Pair Encoding - subword tokenization algorithm |
| Clean Architecture | Software design separating concerns into layers |
| ExecuTorch | PyTorch's framework for on-device AI inference |
| executorch_flutter | Flutter plugin wrapping ExecuTorch for cross-platform ML inference |
| FFI | Foreign Function Interface - mechanism for calling C/C++ code from Dart |
| INT4 | 4-bit integer quantization (~4x smaller than FP32) |
| INT8 | 8-bit integer quantization (~4x smaller than FP32) |
| KV Cache | Key-Value cache storing attention states during autoregressive generation |
| .pte | ExecuTorch model file format (PyTorch ExecuTorch) |
| Quantization | Reducing model precision for efficiency |
| SentencePiece | Unsupervised text tokenizer library by Google |
| TensorData | Data structure for input/output tensors in executorch_flutter |
| XNNPACK | Optimized neural network inference library for ARM/x86 CPUs |

---

## Appendix C: Pre-Development Checklist

Before starting Flutter UI development, the following **blocking tasks** must be completed:

### C.1 Model Validation (Week 1)

- [ ] **ExecuTorch Dry Run**: Export all models to `.pte` format and run inference in Python
  - [ ] Silero-VAD 6.2
  - [ ] Fun-ASR-Nano-2512
  - [ ] PaddleOCR Detection (DBNet) - **separate model**
  - [ ] PaddleOCR Recognition (CRNN/SVTR) - **separate model**
  - [ ] HY-MT1.5-1.8B
- [ ] Document any unsupported operators
- [ ] Prepare fallback plan if critical operators fail (TFLite, ONNX Runtime)

### C.2 Quantization (Week 1-2)

- [ ] Quantize HY-MT1.5-1.8B to **INT4** (<1 GB target)
- [ ] Quantize Fun-ASR-Nano to INT8
- [ ] Quantize PaddleOCR Detection to INT8
- [ ] Quantize PaddleOCR Recognition to INT8
- [ ] Validate accuracy after quantization (compare to FP32 baseline)

### C.3 Tokenizer Implementation (Week 2)

- [ ] Identify tokenizer type for HY-MT1.5 (SentencePiece/BPE/other)
- [ ] Obtain vocabulary files (`.model` or `.vocab`)
- [ ] Implement tokenizer in Dart or via FFI (`libsentencepiece`)
- [ ] Create validation test suite against Python reference
- [ ] Implement detokenizer

### C.4 Audio Pipeline (Week 2)

- [ ] Implement 16kHz resampling from device mic input (44.1kHz/48kHz → 16kHz)
- [ ] Implement stereo-to-mono conversion
- [ ] Implement float32 normalization to [-1.0, 1.0]
- [ ] Test with `flutter_sound` or equivalent

### C.5 OCR Pipeline (Week 2-3)

- [ ] Implement image preprocessing for Detection model (resize to 640x640)
- [ ] Implement bounding box parsing from Detection output
- [ ] Implement crop & resize logic for text regions
- [ ] Implement Recognition model input preprocessing
- [ ] Test full Detection → Crop → Recognition pipeline

### C.6 Memory Profiling (Week 3)

- [ ] Profile memory usage on target devices (iPhone 13, mid-range Android)
- [ ] Verify total RAM usage <1.5 GB with single feature active
- [ ] Test model loading/unloading lifecycle
- [ ] Validate no OOM crashes on 4 GB RAM devices
- [ ] **KV Cache Testing**: Generate 64+ token translations, monitor memory growth
- [ ] Verify `max_new_tokens` limit prevents OOM on long sentences

### C.7 Go/No-Go Checkpoint

Before proceeding to Flutter UI development:

| Criterion | Status |
|-----------|--------|
| All models export to `.pte` successfully | ⬜ |
| HY-MT INT4 model size < 1 GB | ⬜ |
| Tokenizer produces identical output to Python | ⬜ |
| Memory stays < 1.5 GB on 4 GB device | ⬜ |
| OCR two-stage pipeline works end-to-end | ⬜ |

**If any criterion fails**: Investigate alternatives before writing Flutter code.

---

*Document End*
